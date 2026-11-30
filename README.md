# TrueTestAuth

**Behavioral-biometric online assessment platform** — it checks that the person taking an online exam is the person who enrolled, using **keystroke dynamics** (typing rhythm).

TrueTestAuth is a Streamlit application that combines **behavioral authentication**, **continuous identity verification**, **timed MCQ and descriptive exams**, **tab-leave detection** and an **auto-graded C++ coding lab** for faculty and students.

Faculty build exams and labs, enroll students and review scores alongside a typing-confidence history. Students type a phrase to enroll their rhythm, are re-checked at login, at the exam gate and every 30 seconds while they work, and see their score as soon as they submit.

> **Status:** a working academic prototype. See [Limitations](#limitations) for what is fixed and what is still open.

---

## Contents

1. [At a glance](#at-a-glance)
2. [Key features](#key-features)
3. [Tech stack](#tech-stack)
4. [System architecture](#system-architecture)
5. [Event pipeline (browser → server)](#event-pipeline-browser--server)
6. [Roles, pages and navigation](#roles-pages-and-navigation)
7. [End-to-end workflows](#end-to-end-workflows)
8. [Behavioral authentication](#behavioral-authentication)
9. [Attempt limits and lockouts](#attempt-limits-and-lockouts)
10. [Exam lifecycle](#exam-lifecycle)
11. [Leaving the exam tab](#leaving-the-exam-tab)
12. [Grading and integrity](#grading-and-integrity)
13. [C++ coding labs](#c-coding-labs)
14. [Data model](#data-model)
15. [Evidence: benchmark results](#evidence-benchmark-results)
16. [Installation and setup](#installation-and-setup)
17. [Demo environment](#demo-environment)
18. [Administration](#administration)
19. [Security considerations](#security-considerations)
20. [Verification](#verification)
21. [Limitations](#limitations)
22. [Roadmap and future scope](#roadmap-and-future-scope)
23. [Release history](#release-history)
24. [Project structure](#project-structure)
25. [License](#license)
26. [Author](#author)

---

## At a glance

| | |
| --- | --- |
| Roles | Faculty, Student |
| Database | One SQLite file, 15 tables |
| Code | about 6,000 lines of Python and 1,100 lines of browser code (non-blank) |
| Browser → server events | 15 event kinds through one dispatcher |
| Typing features | 13 per sample |
| Authentication | Per-user profile distance (75%) + optional LSTM (25%) |
| Exam types | MCQ (auto-graded) and descriptive (stored for manual marking) |
| Anti-cheating | Paste/copy/cut blocking, tab-leave detection, attempt limits, heartbeat |
| Labs | C++17, sample and hidden tests, per-test points |
| Benchmark | 8 methods on the CMU keystroke dataset (51 typists); see [Evidence](#evidence-benchmark-results) |

```mermaid
mindmap
  root((TrueTestAuth))
    Identity
      Keystroke enrollment x10
      Login phrase check
      Exam identity gate
      Continuous checks every 30 s
    Assessment
      Timed exam window
      MCQ auto-grading
      Descriptive answers
      Autosave and Resume
    Integrity
      Paste / copy / cut blocking
      Tab-leave detection
      Attempt limits and lockouts
      Integrity grade
    Coding labs
      C++17 editor
      Hidden tests with points
      Local g++ / Judge0 / Piston
    Faculty tools
      Enroll students
      Reports and CSV export
      Reschedule and reopen
```

**Project level.** A capstone-grade prototype: broad and working end to end, with a real benchmark behind the authentication idea. It is not production-ready because the anti-cheating rules run in the browser, student code is not sandboxed, and no automated tests are committed.

| Area | Level (5 = production) | Why |
| --- | :---: | --- |
| Feature breadth | 4 | Two roles, exams, labs, enrollment, reports, lockouts |
| Authentication idea and evidence | 3 | Real benchmark; demo training data is synthetic |
| Data and persistence | 4 | Transactions, one-time migration, saved drafts, server-side counters |
| Security hardening | 2 | Browser-side rules, unsandboxed code, unescaped HTML |
| Automated tests | 1 | None committed |
| Deployability | 2 | One machine, server-local clock, Streamlit session state |

---

## Key features

- **Two roles** with separate workflows. Faculty choose which registered students join their course.
- **Behavioral enrollment and authentication.** Students type a fixed phrase (`the quick brown fox jumps`) 10 times at registration; a per-user profile is built from 13 typing features.
- **Continuous verification** during exams and labs, with a confidence status (Verified, Warning, Flagged) logged at every check.
- **Copy, paste, cut, context-menu and drag-and-drop blocking** in the assessment editors; paste attempts are logged and lower the integrity grade.
- **Leave-the-exam detection.** Switching tab, minimising the browser, clicking another window or (optionally) leaving fullscreen is recorded. The first leave warns; reaching the limit submits the exam automatically. Faculty can reopen after a false alarm.
- **Attempt limits.** Wrong passwords and failed typing checks lock for 15 minutes; counters live in the database, so a refresh cannot reset them. Faculty see the alerts.
- **Exam window.** Each exam opens at its date and start time and stays open for a window; faculty can reschedule it at any time. Waiting students see a live countdown.
- **Saved answers and Resume.** Answers are stored as drafts while students work. A refresh or crash shows **Resume** with the original deadline; expired attempts are submitted and graded automatically.
- **MCQ auto-grading** against an answer key that never leaves the server.
- **C++ coding labs** with sample and hidden tests, per-test points, Run and Submit, and submission history.
- **PDF question-paper text extraction** with `pdfplumber`.
- **Faculty reports.** Confidence statistics, flag counts, timelines, per-exam summary, integrity grade, CSV export.
- **Password management.** Change password in the app; an admin script resets a forgotten one.
- **Runs without TensorFlow.** If TensorFlow is missing, the app falls back to profile-only verification.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Application | Python 3.11, Streamlit (≥ 1.40), Pandas, NumPy, Requests, python-dotenv, pdfplumber |
| Machine learning | TensorFlow CPU / Keras LSTM (optional), NumPy z-score profile scoring |
| Frontend | HTML, CSS, JavaScript as a Streamlit custom component (`tp_widget`) |
| C++ execution | Local `g++` / `clang++`; optional Judge0 (RapidAPI) or a self-hosted Piston server |
| Persistence | SQLite (`data/truetestauth.db`) through Python's built-in `sqlite3` |
| Dev environment | Dev Container (Python 3.11, `g++` from `packages.txt`), VS Code settings |

---

## System architecture

### Layered view

```mermaid
flowchart TB
    subgraph L1["Presentation layer (browser)"]
        direction LR
        SP["Streamlit pages<br/>forms · tables · charts"]
        TW["tp_widget iframe<br/>frontend/index.html"]
    end

    subgraph L2["Application layer (app.py)"]
        direction LR
        RT["Router<br/>role + page"]
        SS["Session state<br/>login · exam · lab"]
        DP["Payload dispatcher<br/>15 event kinds · nonce de-dup"]
        RULES["Exam rules<br/>window · drafts · leaves · grading"]
        PG["Faculty & student pages"]
    end

    subgraph L3["Domain services"]
        direction LR
        ML["BehavioralAuthModel<br/>ml_model.py"]
        CC["CppCompiler<br/>compiler.py"]
        DM["DataManager<br/>data_manager.py"]
    end

    subgraph L4["Storage & external"]
        direction LR
        DB[("SQLite<br/>15 tables")]
        MF[("Model files<br/>profiles.json · lstm_model.keras · metadata.json")]
        GCC["Local g++ / clang++"]
        EXT["Judge0 API / own Piston<br/>(optional)"]
    end

    SP <-->|rerun| RT
    TW -->|JSON events| DP
    RT --> PG
    PG <--> SS
    DP --> RULES
    DP --> ML
    DP --> CC
    PG & RULES --> DM
    DM --> DB
    ML --> MF
    CC --> GCC
    CC -.->|fallback| EXT
```

### Component view

```mermaid
flowchart LR
    subgraph Browser
        P[Streamlit page]
        W["tp_widget<br/>• key capture (down/up)<br/>• 13-feature extraction<br/>• paste/copy/cut block<br/>• autosave every 8 s<br/>• typing check every 30 s<br/>• focus poll 0.5 s<br/>• heartbeat 30 s<br/>• C++ editor"]
    end
    subgraph Server["Streamlit server"]
        A["app.py<br/>pages · dispatcher · rules"]
        U["ui_components.py<br/>student navbar"]
    end
    DM[("DataManager<br/>SQLite")]
    M["BehavioralAuthModel<br/>profile 0.75 + LSTM 0.25"]
    C["CppCompiler<br/>local g++ → own Piston → Judge0"]
    S["seed_demo.py<br/>reset_password.py"]

    P <--> A
    W -->|events| A
    A --> U
    A <--> DM
    A --> M
    A --> C
    S --> DM
    S --> M
```

### Deployment view

```mermaid
flowchart LR
    subgraph Client["Student / faculty machine"]
        BR["Web browser<br/>(Chrome, Edge, Firefox ...)"]
    end
    subgraph Host["Single host (or Dev Container)"]
        ST["streamlit run app.py<br/>port 8501"]
        FS[("data/truetestauth.db")]
        MD[("models/behavioral_auth_model_lstm/")]
        GPP["g++ toolchain"]
    end
    J0["Judge0 (RapidAPI)"]
    PI["Self-hosted Piston"]

    BR <-->|HTTP + WebSocket| ST
    ST --- FS
    ST --- MD
    ST --- GPP
    ST -.->|JUDGE0_API_KEY| J0
    ST -.->|PISTON_URL| PI
```

### Modules

| File | Lines | Responsibility |
| --- | ---: | --- |
| [`app.py`](app.py) | 2,983 | All pages, session state, event dispatcher, exam rules, grading, tab-leave handling |
| [`data_manager.py`](data_manager.py) | 1,374 | SQLite schema, every query, password hashing, exam window rules, attempt limits, integrity grade |
| [`frontend/index.html`](frontend/index.html) | 1,104 | Browser component: capture, paste block, autosave, focus watch, heartbeat, lab editor |
| [`ui_components.py`](ui_components.py) | 551 | Reusable UI helpers; only the student navbar is still used |
| [`compiler.py`](compiler.py) | 437 | C++ execution through three engines, verdicts, hidden-test grading |
| [`ml_model.py`](ml_model.py) | 347 | Feature extraction, per-user profile score, LSTM, persistence |
| [`seed_demo.py`](seed_demo.py) | 263 | Demo faculty, students, exam, lab and starter model |
| [`reset_password.py`](reset_password.py) | 48 | Admin tool to reset a forgotten password |

Line counts are non-blank lines.

---

## Event pipeline (browser → server)

The browser never calls an HTTP API. The `tp_widget` component sends a JSON value back to Streamlit; the next rerun passes it to `_handle_payload()` in `app.py`. Every payload carries a random **nonce**; a nonce seen before is ignored, so a rerun cannot apply the same event twice.

```mermaid
sequenceDiagram
    autonumber
    participant W as tp_widget (iframe)
    participant ST as Streamlit runtime
    participant D as _handle_payload
    participant H as Handler
    participant DB as DataManager / Model
    W->>ST: setComponentValue({kind, nonce, ...})
    ST->>D: rerun with payload
    D->>D: nonce already processed?
    alt duplicate
        D-->>ST: ignore
    else new
        D->>H: route by kind
        H->>DB: score / save / grade
        DB-->>H: result
        H-->>ST: update session_state
        ST-->>W: redraw with new args
    end
```

| Kind | Sent from | Handler does |
| --- | --- | --- |
| `reg_sample` | Registration step 2 | Collect one of 10 enrollment samples |
| `enrollment_sample` | Enrollment | Store a sample and update the profile |
| `login_verify` | Login typing check | Score the phrase; log in or count a failure |
| `verify_phrase` | Exam identity gate | Score the phrase; unlock the exam or count a failure |
| `exam_continuous_check` | Exam (every 30 s) | Free-text score, log Verified / Warning / Flagged, checkpoint answers |
| `exam_answer` | Exam autosave | Update the draft (ignored after deadline + 2 s) |
| `exam_cp_event` | Exam editor | Log a blocked paste / copy / cut |
| `exam_focus_event` | Exam focus watcher | Count a leave; auto-submit at the limit |
| `exam_focus_return` | Exam focus watcher | Record how long the leave lasted |
| `exam_heartbeat` | Exam (every 30 s) | Track the longest silence of the page |
| `lab_run` | Lab editor | Compile and run with custom stdin |
| `lab_submit` | Lab editor | Grade against hidden tests and save |
| `lab_continuous_check` | Lab (every 30 s) | Free-text typing check on code |
| `lab_paste` | Lab editor | Log a blocked paste |
| `lab_code_update` | Lab editor | Keep the code in session state |

---

## Roles, pages and navigation

| Role | Page | What it does |
| --- | --- | --- |
| Faculty | Overview | Metrics, recent activity, integrity alerts (24 h): low-confidence flags and students who hit an attempt limit |
| | Exam Management | Create exams (with PDF text extraction), Active exams with live status and **Reschedule**, Submissions with tab-leave drill-down and **Reopen** |
| | Code Lab | Create labs and problems, review lab submissions |
| | Students | Pick from registered students to **enroll**, or remove them from the course |
| | Reports | Per-student confidence timeline, per-exam summary, academic history, CSV export |
| | Settings | Course name, account, change password, enrolled students |
| Student | Your Courses | Courses the faculty enrolled them in |
| | Course page | Exams (Upcoming, Open, In progress, Submitted, Closed) with countdown, and Labs |
| | Identity gate | Exam rules, "I agree", then the phrase check |
| | Exam portal | Timer, question navigator, live confidence gauge |
| | Lab portal | Problem statement, C++ editor, Run and Submit |
| | Result | Score, per-question result, integrity grade, paste count |
| | Account | Change password |

### Navigation map

```mermaid
flowchart TB
    L["Login / Register<br/>(choose role)"] -->|faculty| FO
    L -->|student + typing check| SC

    subgraph Faculty
        FO[Overview] --- FE[Exam Management]
        FO --- FL[Code Lab]
        FO --- FS[Students]
        FO --- FR[Reports]
        FO --- FT[Settings]
    end

    subgraph Student
        SC[Your Courses] --> CD[Course page]
        SC --> AC[Account]
        CD -->|Start exam| EV[Identity gate]
        EV -->|verified| EP[Exam portal]
        EP -->|Submit / timeout / leave limit| RS[Result]
        CD -->|Open lab| LP[Lab portal]
    end
```

---

## End-to-end workflows

### Overall platform workflow

```mermaid
flowchart LR
    subgraph F["Faculty"]
        F1[Register with course name] --> F2[Enroll registered students]
        F2 --> F3[Create exam / lab]
        F3 --> F7[Monitor Overview alerts]
        F7 --> F4[Review submissions]
        F4 --> F5[Reports + CSV export]
        F4 -.->|false alarm| F6[Reopen attempt]
    end
    subgraph S["Student"]
        S1[Register + type phrase x10] --> S2[Login + typing check]
        S2 --> S3[Open course]
        S3 --> S4[Identity gate]
        S4 --> S5[Take exam / lab<br/>continuous checks]
        S5 --> S6[See score + integrity]
    end
    F2 -.->|course appears| S3
    F3 -.->|exam / lab appears| S3
    S5 -.->|logs + submission| F4
```

### Student registration

```mermaid
flowchart TD
    A([Start]) --> B["Step 1: account details<br/>name, username, password"]
    B --> C{Username free?}
    C -- no --> B
    C -- yes --> D["Step 2: type the phrase<br/>'the quick brown fox jumps'"]
    D --> E["Browser extracts 13 features<br/>(reg_sample event)"]
    E --> F{10 samples?}
    F -- no --> D
    F -- yes --> G["Step 3: create account<br/>save samples, build profile"]
    G --> H["Retrain LSTM<br/>(needs ≥ 2 enrolled students)"]
    H --> I([Wait for faculty to enroll you])
```

Students no longer pick a course at registration: faculty enroll them from the **Students** page, and only then do that faculty's exams and labs appear.

### Student journey (sequence)

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant W as tp_widget (browser)
    participant A as Streamlit app
    participant DB as SQLite + model
    S->>A: Register (name, username, password)
    W->>A: Type phrase x10, 10 feature vectors
    A->>DB: Create user, save samples, build profile
    Note over A: Faculty enrolls the student (Students page)
    S->>A: Login (username + password)
    A->>DB: Lock check, verify PBKDF2 hash
    W->>A: login_verify (phrase features)
    A->>DB: Profile + LSTM score >= 0.45 ?
    S->>A: Open course, Start exam
    A->>DB: Window open? Agree to rules, identity gate
    A->>DB: Start draft + deadline
    loop while working
        W->>A: Answers (8 s), typing check (30 s), heartbeat (30 s)
        A->>DB: Update draft, log confidence
    end
    S->>A: Submit (or time runs out / leave limit)
    A->>DB: Grade MCQ, integrity, save, delete draft
    A-->>S: Score and per-question result
```

### Login with typing check

```mermaid
flowchart TD
    A([Enter username + password]) --> B{Password<br/>locked?}
    B -- yes --> X[Show minutes remaining]
    B -- no --> C{Password correct?<br/>case-insensitive if unique}
    C -- no --> C1[Record failure<br/>5 in 15 min → lock] --> A
    C -- yes --> D{Role}
    D -- faculty --> OK([Faculty Overview])
    D -- student --> E{Model trained?}
    E -- no --> OK2([Your Courses])
    E -- yes --> F[Type the phrase]
    F --> G{Typing check<br/>locked?}
    G -- yes --> X
    G -- no --> H{"confidence ≥ 0.45?"}
    H -- yes --> OK2
    H -- no --> H1[Record failure<br/>3 in 15 min → lock] --> F
```

### Faculty: create and run an exam

```mermaid
flowchart LR
    A[Create exam form] --> B["Title, subject, date,<br/>start time, duration, window"]
    B --> C["Tab-leave limit (default 2)<br/>fullscreen on/off"]
    C --> D["Questions: MCQ (4 options + key)<br/>or descriptive · optional PDF import"]
    D --> E[(exams table)]
    E --> F[Active exams<br/>Upcoming / Open / Closed]
    F -->|Reschedule| B
    E --> G[Submissions tab]
    G --> H["Score · integrity · tab leaves<br/>per-question chosen vs correct"]
    H -->|false alarm| I[Reopen for this student]
```

---

## Behavioral authentication

Verification answers *"is this sample this user's?"*, not *"who is this?"*. Each student has a **profile**: the mean and spread of every feature over their enrollment samples (at least 5, normally 10). A new sample is scored by its distance from that profile, so enrolling other students never changes anyone's score and a single enrolled user is enough.

### Pipeline

```mermaid
flowchart LR
    K["Key events<br/>{key, downTime, upTime}"] --> P["Drop pauses > 1.5 s"]
    P --> F[13 features]
    F --> PH["Phrase context<br/>login, exam gate<br/>8 features vs profile"]
    F --> FR["Free-text context<br/>exam answers, code<br/>2 key-hold features, x1.6 wider"]
    PH --> SC["Distance score<br/>exp(-0.5 (d/2)^2)<br/>d = RMS z-distance"]
    FR --> SC
    L["LSTM probability<br/>phrase only, if TensorFlow"] --> DEC
    SC --> DEC["Confidence<br/>phrase: 0.75 score + 0.25 LSTM<br/>free text: score only"]
    DEC --> ST{{"≥ 0.65 Verified<br/>0.45 – 0.65 Warning<br/>< 0.45 Flagged"}}
```

### Where verification happens

```mermaid
timeline
    title Identity checks across one student's session
    Registration : 10 phrase samples build the profile
    Login : Phrase check (≥ 0.45), 3 failures lock 15 min
    Exam gate : Phrase check per exam, 3 failures lock that exam 15 min
    During exam : Free-text check every 30 s on the last 160 keys
    During lab : Free-text check every 30 s on code and stdin typing
    Submission : Average confidence feeds the integrity grade
```

### The 13 features

`mean_dwell`, `std_dwell`, `median_dwell`, `max_dwell`, `mean_flight`, `std_flight`, `median_flight`, `min_flight`, `typing_speed_wpm`, `dwell_flight_ratio`, `rhythm_consistency`, `total_time_ms`, `n_keys`.

*Dwell* is how long a key is held; *flight* is the gap between releasing one key and pressing the next. `frontend/index.html` computes the same vector in the browser, in the same order as `ml_model.py`.

```text
 key A           key B
 ┌──────┐        ┌──────┐
 │ down │  dwell │ up   │
 ├──────┼────────┤      │
        └─flight─┘
```

### Scoring contexts

| Context | Used for | Features compared | LSTM |
| --- | --- | --- | --- |
| Phrase | Login, exam identity gate | 8: mean/median/std dwell and flight, typing speed, dwell/flight ratio | Yes (25%) |
| Free text | Checks during exams and labs | 2: `mean_dwell`, `median_dwell`, with 1.6x wider tolerance | No |

- Each feature has a minimum tolerated spread (7% to 30% of the user's mean) so very consistent typists are not over-strict.
- Typing gaps longer than 1.5 s are treated as pauses and excluded from flight and timing features.
- The small LSTM weight means it can neither lock out a genuine user nor admit an impostor on its own.

### Score against distance

| Distance `d` from profile | 0 | 1 | 1.86 | 2 | 2.53 | 3 | 4 | 6 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Profile score | 1.00 | 0.88 | 0.65 | 0.61 | 0.45 | 0.32 | 0.14 | 0.01 |
| Status | Verified | Verified | edge | Warning | edge | Flagged | Flagged | Flagged |

```mermaid
xychart-beta
    title "Profile score vs RMS z-distance"
    x-axis "distance d" [0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 5, 6]
    y-axis "score" 0 --> 1
    line [1.00, 0.97, 0.88, 0.75, 0.61, 0.46, 0.32, 0.22, 0.14, 0.04, 0.01]
```

### Normalization and LSTM

The LSTM input is scaled with a manual per-feature z-score, `X_scaled = (X - mean) / (std + 1e-8)`. Features that are constant in training are zeroed and values are clipped to ±8. The learned arrays are stored in `metadata.json`.

```mermaid
flowchart LR
    I["Input<br/>(13, 1)"] --> L1["LSTM 64<br/>return_sequences"] --> D1["Dropout 0.30"]
    D1 --> L2["LSTM 32"] --> D2["Dropout 0.30"]
    D2 --> DN["Dense 32<br/>ReLU"] --> D3["Dropout 0.15"]
    D3 --> O["Dense n_users<br/>Softmax"]
```

| Parameter | Value |
| --- | --- |
| Epochs / batch size | 80 / 16 |
| Optimizer / learning rate | Adam / `1e-3` |
| Loss | `sparse_categorical_crossentropy` |
| Validation split | `0.15` when at least 10 samples exist |

The LSTM needs at least two distinct users to train; a single user is verified by their profile alone. TensorFlow is optional: without it the LSTM term is skipped.

### Model lifecycle

```mermaid
flowchart LR
    A[New student enrolls] --> B[Samples saved in SQLite]
    B --> C[retrain_model]
    C --> D["Rebuild every profile<br/>+ fit LSTM (≥ 2 users)"]
    D --> E[("profiles.json<br/>lstm_model.keras<br/>metadata.json")]
    E --> F["load_model()<br/>cached by file mtime"]
    F --> G[predict at login / gate / checks]
    F -.->|missing profile| H[Backfill from samples]
```

`models/behavioral_auth_model_lstm/` is git-ignored, so a fresh clone creates it with `python seed_demo.py`. The demo model is trained on **synthetic data**: 15 generated samples for each of three invented typing profiles (`alice_cs`, `bob_cs`, `charlie`).

---

## Attempt limits and lockouts

| Kind | Limit | Lock | Scope |
| --- | :---: | :---: | --- |
| `password` | 5 wrong passwords | 15 min | Username (case-insensitive) |
| `login_phrase` | 3 failed typing checks after login | 15 min | Username |
| `exam_gate` | 3 failed identity checks | 15 min | Username + exam |

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Open: success (resets the count)
    Open --> Counting: failure
    Counting --> Counting: failure (below limit)
    Counting --> Open: success
    Counting --> Locked: limit reached
    Locked --> Locked: attempts ignored by the server
    Locked --> Open: oldest failure ages out (15 min)
```

Attempts are stored in `verify_attempts` (rows older than 7 days are pruned), so a refresh, a new tab or restarting the exam cannot reset the count, and the server ignores even a forged request while locked. Faculty see locked students on the **Overview**. A forgotten password is reset with [`reset_password.py`](#administration), which also clears the lock.

---

## Exam lifecycle

An exam opens at its date and start time and stays open for a window (default: its duration). A student who starts gets the full duration, or less if the window closes first. All timing uses the **server clock**.

```mermaid
gantt
    title Example - 30 minute exam, window open for 60 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Window
    Window open, students may start :active, w, 10:00, 60m
    section Attempts
    Student A full 30 min :a, 10:10, 30m
    Student B cut by window close :crit, b, 10:50, 10m
```

Student C tries at 11:05 and is turned away because the window has closed.

A student waiting on the course page sees an "opens in ..." countdown; the exam list re-checks the clock every 5 seconds (a Streamlit fragment), so the exam flips from Upcoming to Open and the **Start exam** button appears without a refresh.

### Exam window states

```mermaid
stateDiagram-v2
    [*] --> Upcoming
    Upcoming --> Open: start time reached
    Open --> Closed: window ends
    Closed --> Upcoming: faculty Reschedule (future)
    Closed --> Open: faculty Reschedule (now)
```

If an exam's date cannot be parsed it is treated as always open, so old data never locks students out.

### States of one attempt

```mermaid
stateDiagram-v2
    [*] --> NotStarted
    NotStarted --> Rules: Start (only while Open)
    Rules --> IdentityGate: tick "I agree"
    IdentityGate --> InProgress: phrase confidence >= 0.45
    IdentityGate --> Locked: 3 failures
    Locked --> IdentityGate: after 15 min
    InProgress --> InProgress: refresh, then Resume (same deadline)
    InProgress --> Submitted: Submit
    InProgress --> AutoSubmitted: deadline passes
    InProgress --> AutoSubmitted: tab-leave limit reached
    AutoSubmitted --> InProgress: faculty Reopen
    AutoSubmitted --> Submitted: graded
    Submitted --> [*]
```

*In progress* is a row in `exam_drafts`.

### Saving answers

```mermaid
flowchart LR
    T[Student types] --> TR["Browser triggers<br/>every 8 s while changed<br/>blur, option click, tab hidden<br/>each 30 s check"]
    TR --> EV[exam_answer event]
    EV --> G["Server guard<br/>ignore if past deadline + 2 s"]
    G --> DR[("exam_drafts<br/>UPDATE only")]
    DR -.->|Resume reads it back| RS[Resume exam<br/>answers + original deadline]
    DR -.->|deadline passed| FX["_finalize_expired<br/>grade + submit"]
```

The server only **updates** an existing draft, so a late save cannot revive an attempt that was already submitted. Expired drafts are submitted and graded when the student opens their course page or when faculty open the exam's Submissions tab.

---

## Leaving the exam tab

Faculty choose, per exam, a **tab-leave limit** (default 2 for new exams; 0 turns the rule off) and whether **fullscreen** is required (Create exam, or Reschedule on an existing exam).

```mermaid
sequenceDiagram
    autonumber
    participant B as Exam page (browser)
    participant A as app.py
    participant DB as focus_events / exam_monitor
    loop every 0.5 s
        B->>B: hidden? focus lost? fullscreen exited?
    end
    loop every 30 s
        B->>A: exam_heartbeat
        A->>DB: update last_beat, max_gap
    end
    B->>B: student leaves
    alt back within 2 s
        B->>B: forgiven, nothing sent
    else away ≥ 2 s
        B->>A: exam_focus_event (cause, episode, answers) x2, 0.4 s apart
        A->>DB: record leave (one per episode)
        alt leaves < limit
            A-->>B: "Warning 1 of 2"
        else leaves = limit
            A->>DB: save answers, auto-submit, delete draft
            A-->>B: exam ended
        end
        B->>A: exam_focus_return (away_ms)
        A->>DB: store real duration
    end
```

| Step | What happens |
| --- | --- |
| Before the exam | The identity gate shows the rules; the student must tick "I agree" before **Enter Exam** is enabled |
| During the exam | One poll loop checks every 0.5 s whether the page is hidden, the window lost focus, or fullscreen was exited |
| Short glance | A leave shorter than **2 seconds** is forgiven |
| 1st leave | Reported to the server (twice, the server counts the episode once). A red warning is shown |
| Limit reached | The server submits the saved answers at once, grades MCQs, and marks the submission "auto-submitted" |
| Faculty view | Submissions table has a **Tab leaves** column; the drill-down lists each leave (time, kind, duration) and offers **Reopen for this student** |
| Reopen | Removes the auto-submission, excuses the leaves (kept for the record), and restores the answers as a draft with the time that was left |
| Heartbeat | A silence longer than 3 minutes is shown to faculty: a lost connection or a tampered page |

**What this can and cannot do.** A web page cannot stop a student from switching windows; it can only notice and react. It cannot see a second device or a monitor that is never clicked. To truly lock the computer, run the exam in a lockdown browser such as Safe Exam Browser. The rule applies to exams only, not to code labs.

---

## Grading and integrity

### MCQ grading and the answer key

The key stays on the server: the exam component receives each question without `correct`, `explanation` or `slide`.

```mermaid
flowchart LR
    subgraph Browser
        Q[Question text + 4 options<br/>no answer key]
        A[Student picks a letter]
    end
    subgraph Server
        X[(Exam row<br/>correct letter + marks)]
        G[Grader: chosen == correct → marks]
    end
    X -->|questions only| Q
    A -->|"answers {q1: B}"| G
    X --> G
```

Students see their score and a right, wrong or not-answered result per question, never the key. Faculty see score out of total and, per question, the chosen and correct options. Descriptive answers are stored for manual marking.

### Integrity grade

`DataManager.calculate_integrity_score()` combines typing confidence with the conduct record (pastes and tab leaves):

```mermaid
flowchart TD
    A[Average typing confidence] --> C{Any typing<br/>checks ran?}
    P["Paste score<br/>0 → 100 · 1 → 80 · 2 → 55 · 3+ → 20"] --> M
    L["Leave score<br/>0 → 100 · 1 → 70 · 2+ → 30"] --> M
    M["Conduct = min(paste, leave)"] --> C
    C -- yes --> S1["integrity = 0.6 × confidence×100<br/>+ 0.4 × conduct"]
    C -- "no (e.g. MCQ-only)" --> S2[integrity = conduct]
    S1 & S2 --> G{{"≥ 70 High<br/>40 – 70 Suspicious<br/>< 40 Flagged"}}
```

An MCQ-only exam has no typing checks; that is treated as *missing evidence*, not 0% confidence.

Resulting integrity with no tab leaves (H = High, S = Suspicious, F = Flagged):

| Pastes ↓ / Avg confidence → | 40% | 60% | 80% | 100% |
| --- | :---: | :---: | :---: | :---: |
| 0 | 64 S | 76 H | 88 H | 100 H |
| 1 | 56 S | 68 S | 80 H | 92 H |
| 2 | 46 S | 58 S | 70 H | 82 H |
| 3 or more | 32 F | 44 S | 56 S | 68 S |

### Faculty reports

Average and minimum confidence, number of checks, flag count, a confidence timeline, a per-exam summary, academic history and CSV export.

---

## C++ coding labs

Faculty create labs with problems (difficulty, statement, time and memory limit, sample test, hidden tests with points, starter code). Students get an editor with **Run**, **Submit**, **Reset**, custom input, line numbers and behavioral monitoring. After **Submit**, students see a verdict and points per hidden test (Accepted, Wrong answer, Runtime error, Time limit exceeded or Compile error) but never its input or expected output; those details are shown only to faculty.

```mermaid
sequenceDiagram
    autonumber
    actor S as Student
    participant W as Lab editor
    participant A as app.py
    participant C as CppCompiler
    participant DB as lab_submissions
    S->>W: Run (code + custom stdin)
    W->>A: lab_run
    A->>C: compile_and_run
    C-->>A: stdout, stderr, exit code, time
    A-->>W: show result
    S->>W: Submit
    W->>A: lab_submit
    loop each hidden test
        A->>C: compile + run with test input
        C-->>A: output
        A->>A: compare trimmed output → points
    end
    A->>DB: save score, attempt number, engine
    A-->>W: verdict + points per test (no inputs/outputs)
```

### Execution engines

`CppCompiler(prefer_local=True)` tries engines in this order until one works:

```mermaid
flowchart TD
    A[compile_and_run] --> B{"g++ / clang++<br/>available?"}
    B -- yes --> L["Local: -std=c++17 -O2 -pipe<br/>timeout, output cap,<br/>rlimits on Linux/macOS"]
    L --> R{Engine itself failed?}
    R -- "no: program ran<br/>(even crash / TLE)" --> OUT([Final result])
    R -- yes --> P
    B -- no --> P{PISTON_URL set?}
    P -- yes --> PI[Own Piston server] --> R2{Engine failed?}
    R2 -- no --> OUT
    R2 -- yes --> J
    P -- no --> J{JUDGE0_API_KEY set?}
    J -- yes --> JU["Judge0 via RapidAPI<br/>language 54, polled by token"] --> OUT
    J -- no --> NONE([No engine available])
```

A program that ran is never re-run elsewhere or sent to a third party, even if it crashed, printed nothing or timed out. Crashes with no output are reported as a readable runtime error (for example "access violation" or "stack overflow"). The public Piston server (`emkc.org`) has rejected all requests since 2026-02-15, so Piston is used only with your own server. Each hidden test compiles the code again, which is simple but slow.

---

## Data model

Everything lives in `data/truetestauth.db`. Each call opens its own short connection, so many Streamlit sessions can read and write at once, and writes are transactions. `DataManager` is the only code that talks to the database. Passwords are stored as salted PBKDF2 hashes and all queries use bound parameters.

```mermaid
erDiagram
    users ||--o{ samples : "typing samples"
    users ||--o{ enrollments : "student / faculty"
    users ||--o{ exams : "faculty owns"
    users ||--o{ labs : "faculty owns"
    users ||--o{ materials : "reserved, unused"
    users ||--o{ verify_attempts : "login / gate attempts"
    exams ||--o{ exam_drafts : "attempt in progress"
    exams ||--o{ exam_submissions : "final answers"
    exams ||--o{ focus_events : "tab leaves"
    exams ||--o{ exam_monitor : "heartbeat"
    exam_drafts }o--|| exam_submissions : "becomes"
    labs ||--o{ lab_submissions : "attempts"
    exam_submissions }o--o{ auth_logs : "same session_id"
    exam_submissions }o--o{ cp_logs : "same session_id"

    users {
        text username PK
        text password_hash
        text role
        text course_name
        text enrollment_no
        int enrolled
    }
    samples {
        int id PK
        text username FK
        text features
    }
    enrollments {
        text student PK
        text faculty PK
        real since
    }
    exams {
        text exam_id PK
        text faculty FK
        text date
        text start_time
        int duration_mins
        int window_mins
        int max_leaves
        int require_fullscreen
        text questions
    }
    exam_drafts {
        text username PK
        text exam_id PK
        text session_id
        text answers
        real started_at
        real deadline
    }
    exam_submissions {
        text username PK
        text exam_id PK
        text session_id
        text answers
        int score
        text integrity
        real avg_conf
        int cp_count
    }
    labs {
        text lab_id PK
        text faculty FK
        text problems
    }
    lab_submissions {
        text submission_id PK
        text username
        text lab_id FK
        text problem_id
        int score
        int attempts
        text engine_used
    }
    auth_logs {
        int id PK
        text username
        text session_id
        real confidence
        text status
    }
    cp_logs {
        int id PK
        text username
        text session_id
        text event_type
        int chars
    }
    focus_events {
        int id PK
        text username
        text exam_id
        text kind
        int episode
        int away_ms
        int excused
    }
    exam_monitor {
        text username PK
        text exam_id PK
        real last_beat
        real max_gap
    }
    verify_attempts {
        int id PK
        text username
        text kind
        text scope
        int ok
        real confidence
    }
    materials {
        text material_id PK
        text faculty FK
        text slides
        text topics
    }
```

Only key columns are drawn. A fifteenth table, `meta`, records the one-time import of the old JSON files.

| Table | What it stores |
| --- | --- |
| `users` | Account, password hash, role, course name, enrollment number, typing-enrolled flag |
| `samples` | One row per keystroke-feature sample (features as a JSON list) |
| `enrollments` | Which student is in which faculty's course (set by faculty) |
| `exams` | Exam metadata, schedule, window, leave limit, fullscreen flag, questions as JSON |
| `exam_drafts` | One in-progress attempt per student and exam: saved answers and the deadline |
| `exam_submissions` | Final answers, score, integrity result, average confidence, paste count |
| `labs`, `lab_submissions` | Lab definitions and every attempt with per-test results and engine used |
| `auth_logs`, `cp_logs` | Confidence timeline and copy/paste events per session |
| `focus_events` | Each time a student left the exam tab, with an *excused* flag set when faculty reopen |
| `exam_monitor` | Last heartbeat and longest silence of the exam page per attempt |
| `verify_attempts` | Every password and identity-check attempt, for limits and faculty alerts (7-day retention) |
| `materials` | Reserved for lecture slide decks; unused |
| `meta` | Internal flags such as the one-time JSON import |

**Migration:** if the database is empty and old `data/*.json` files exist, they are imported once on start-up. New columns (`window_mins`, `max_leaves`, `require_fullscreen`) are added to older databases automatically. Inspect the data with `sqlite3 data/truetestauth.db` or any SQLite viewer.

---

## Evidence: benchmark results

An earlier notebook tested 8 methods on the CMU keystroke dataset: 51 people, each typing the same password 400 times. Lower error is better. **EER** is the equal error rate; **FRR @ 1% FAR** is how often the real owner is rejected when impostors are held to 1%. The notebook was removed from the working tree; it remains in the Git history: `git show d78e32a:experiments/keystroke_verification.ipynb`.

**Standard protocol** (train on the first 200 attempts, test on the last 200 plus 250 impostor attempts):

| Method | EER (%) | | FRR @ 1% FAR (%) |
| --- | ---: | --- | ---: |
| Z-score distance | 9.31 | `█████████` | 42.04 |
| Scaled Manhattan | 9.60 | `██████████` | 43.31 |
| **TrueTestAuth profile** | **10.44** | `██████████` | **37.84** |
| One-class SVM | 10.67 | `███████████` | 48.76 |
| Mahalanobis | 11.00 | `███████████` | 35.34 |
| Manhattan | 15.29 | `███████████████` | 68.57 |
| Euclidean | 17.05 | `█████████████████` | 75.60 |

```mermaid
xychart-beta
    title "EER (%) - standard protocol, lower is better"
    x-axis ["Z-score", "Sc. Manhattan", "TrueTestAuth", "1-class SVM", "Mahalanobis", "Manhattan", "Euclidean"]
    y-axis "EER %" 0 --> 20
    bar [9.31, 9.60, 10.44, 10.67, 11.00, 15.29, 17.05]
```

**Unseen people** (5-fold split by person, so the neural network is tested on strangers; not comparable with the table above):

| Method | EER (%) | | FRR @ 1% FAR (%) |
| --- | ---: | --- | ---: |
| Z-score distance | 12.51 | `█████████████` | 45.55 |
| Scaled Manhattan | 12.94 | `█████████████` | 46.92 |
| **TrueTestAuth profile** | **13.27** | `█████████████` | **40.80** |
| One-class SVM | 13.44 | `█████████████` | 47.58 |
| Mahalanobis | 13.55 | `██████████████` | 37.46 |
| Siamese network | 16.75 | `█████████████████` | 71.15 |
| Manhattan | 19.90 | `████████████████████` | 73.43 |
| Euclidean | 21.64 | `██████████████████████` | 79.78 |

**What this shows.** The profile method lands in the middle on EER, close to the best simple methods, and has the second-lowest false-reject rate at 1% false accepts (behind Mahalanobis). A Siamese neural network did worse than every simple per-user method at this data size.

**What it does not show.** CMU is a fixed password typed in a lab with 31 features. It cannot test free-text answers and it is not the app's 13 features, so the free-text thresholds are still uncalibrated heuristics.

---

## Installation and setup

### Prerequisites

- Python 3.11
- `g++` or `clang++` for local C++ execution (the dev container installs `g++` from `packages.txt`)

### Setup workflow

```mermaid
flowchart LR
    A[Clone repo] --> B[Create venv] --> C[pip install -r requirements.txt]
    C --> D{Need Judge0 /<br/>own Piston?}
    D -- yes --> E[Copy .env.example → .env]
    D -- no --> F
    E --> F[python seed_demo.py]
    F --> G[streamlit run app.py]
    G --> H[Open localhost:8501]
```

### Install

```bash
git clone https://github.com/erharsh2104/TrueTestAuth.git
cd TrueTestAuth
```

```powershell
# Windows PowerShell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

```bash
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

`requirements.txt` specifies `streamlit>=1.40.0`, `tensorflow-cpu>=2.16.0,<2.21`, `numpy>=1.26.0,<2.4`, `protobuf>=4.25.3,<7`, `pandas>=2.1.0`, `requests>=2.31.0`, `python-dotenv>=1.0.0` and `pdfplumber>=0.10.0`.

### Environment variables

Copy `.env.example` to `.env` only if you want Judge0 or your own Piston server:

| Variable | Purpose |
| --- | --- |
| `JUDGE0_API_KEY` | RapidAPI key for Judge0 (free tier: 50 requests/day) |
| `PISTON_URL` | Your own Piston endpoint, e.g. `http://localhost:2000/api/v2/execute` |
| `MODEL_PATH` | Optional model directory (default `models/behavioral_auth_model_lstm`) |

No secret is included in this repository.

### Seed demo data and run

```bash
python seed_demo.py
streamlit run app.py
```

Open `http://localhost:8501`. The port and theme come from `.streamlit/config.toml` (dark theme, headless, usage statistics off). The Dev Container installs everything and starts the app on port 8501 automatically.

---

## Demo environment

`seed_demo.py` creates or updates:

1. One demo faculty account, `prof_sharma`, course `CS301 - Data Structures`.
2. Three demo students: `alice_cs`, `bob_cs`, `charlie`, already enrolled in that course.
3. 15 synthetic typing samples per student and the starter model.
4. A demo exam, *Mid-Semester Exam — Data Structures*, which opens on the day you seed and stays open for 30 days, with the tab-leave rule on.
5. A demo lab, *Lab 1 — Basic C++ Programming* (Hello, World! Easy; Sum of N Numbers Medium; Palindrome Check Hard).

Demo credentials are in `seed_demo.py`; they are intentionally not reproduced here. Demo students use synthetic typing data, so a real person may not pass their typing check. **Register a new student** to try the full typing flow, then enroll them from the faculty **Students** page.

---

## Administration

```powershell
python reset_password.py --list
```

```powershell
python reset_password.py alice_cs
```

`reset_password.py` lists accounts or sets a new password at a hidden prompt (at least 8 characters). It backs up the database first (`data/*.db.bak-*`, git-ignored) and clears any attempt lock on the account. Users can also change their own password in the app (faculty: **Settings**; students: **Password** / **Account**).

---

## Security considerations

This is an academic prototype and needs hardening before production use.

- **Passwords:** salted PBKDF2-HMAC-SHA256 (200,000 iterations). Legacy unsalted SHA-256 hashes are still accepted and upgraded on the next successful login.
- **Attempt limits:** stored server-side; enforced even against forged component events.
- **Answer key:** never sent to the browser. Hidden lab test inputs and outputs are never sent to students.
- **Client-side restrictions:** clipboard blocking and tab-leave detection run in JavaScript and are not a complete boundary against a modified client; the heartbeat only makes silence visible.
- **C++ execution:** local runs launch student programs as subprocesses. On Linux and macOS CPU-time, memory, file-size and process-count limits apply plus a stripped environment; on Windows only the wall-clock timeout and output cap apply. This is not a sandbox.
- **Database:** a local SQLite file gives transactions and safe concurrent access on one machine, with no per-user access control, auditing or replication.
- **Time:** exam windows use the server's local clock and time zone.

---

## Verification

Changes were exercised with scripted end-to-end checks: Streamlit's test harness driving the real pages against a throwaway database, plus real-browser checks for the exam auto-open countdown.

| Area | Checked | Result |
| --- | --- | :---: |
| Exam window | Upcoming, open and closed states; a bad date never locks students out; Start appears only while open; the gate refuses a closed exam | Pass |
| Auto-open | A waiting student's page flips to Open within about 6 s of the start time | Pass |
| Drafts and resume | Deadline capped by the window; answers survive a new session; Resume restores answers and deadline; expired attempts are graded; a late save cannot revive a finished draft | Pass |
| MCQ form | Options appear on selecting MCQ; blank options rejected; saved exam holds options and key | Pass |
| Scores | Student sees score with per-question results and no key; faculty table matches | Pass |
| Enrollment | No course picker; unenrolled students blocked; enroll selected, enroll all, remove | Pass |

**These check scripts are not in the repository.** Moving them into a `tests/` folder is the cheapest way to keep these guarantees.

---

## Limitations

| Item | Status | Detail |
| --- | :---: | --- |
| Exam times not enforced | Fixed | Window and duration use the server clock |
| Answers lost on refresh | Fixed | Saved as drafts; Resume and automatic submission |
| Scheduled exam stays "Upcoming" | Fixed | The exam list auto-refreshes every 5 s while an exam is waiting |
| Answer key sent to the browser | Fixed | Removed from the component payload |
| Hidden lab tests visible to students | Fixed | Students see verdict and points only |
| MCQ-only exams graded "Suspicious" | Fixed | No typing checks is treated as missing evidence |
| Attempt limits and faculty alerts | Fixed | 5 passwords / 3 login checks / 3 gate checks, 15-minute locks; a lock can also be triggered by someone guessing a username |
| Login is case-sensitive | Fixed | Case-insensitive match when exactly one account fits |
| Student code runs unsandboxed | **Open** | Local g++ runs submitted programs as the server user |
| User text rendered as HTML | **Open** | Names and titles go into `unsafe_allow_html` blocks without escaping |
| LSTM trained on synthetic data | **Open** | 45 generated samples from 3 invented profiles; weight 0.25, skipped for free text |
| Free-text thresholds uncalibrated | **Open** | No real free-text typing data in the project |
| Lab form hidden-test count | **Open** | Raising the count probably needs a save first |
| Countdown uses a deprecated API | **Open** | `components.html` still works but its announced removal date has passed |
| No automated tests committed | **Open** | See [Verification](#verification) |
| Browser-side clipboard blocking | By design | Not a complete anti-cheating mechanism |
| Leaving the exam tab | By design | Detected, not prevented; a second device is invisible. Fullscreen cannot be forced on iPhones |
| Memory limits | By design | `RLIMIT_AS` on Linux and macOS only (128 MB floor) |
| No public REST API | By design | Component events are internal, not HTTP endpoints |

---

## Roadmap and future scope

```mermaid
flowchart LR
    A["1. tests/ suite"] --> B["2. Faculty button<br/>to lift a lock"]
    B --> C["3. Escape user HTML"]
    C --> D["4. Sandbox C++,<br/>compile once per submit"]
    D --> E["5. Real free-text data,<br/>calibrate thresholds"]
    E --> F["6. Fix lab form,<br/>replace components.html"]
    F --> G["7. Server database<br/>for multi-machine"]
```

Candidates, in rough order of value:

1. Commit the check scripts as a `tests/` suite.
2. Add a faculty button to lift a lock early (locks currently expire after 15 minutes).
3. Escape user text rendered as HTML.
4. Sandbox C++ execution and compile once per submission instead of once per test.
5. Collect real free-text typing data and calibrate the thresholds.
6. Fix the lab form's hidden-test count and replace `components.html`.
7. Move to a server database if the app must run on several machines.

---

## Release history

```mermaid
timeline
    title TrueTestAuth milestones (2026)
    Jul : Initial commit, Dev Container
    Sep : LSTM sequence classifier replaces RF + SVM
    Oct : UI redesign, per-user verification
        : CMU benchmark notebook, SQLite storage
        : Exam window, autosave, faculty enrollment
    Nov : TensorFlow optional, compiler crash fix
        : Attempt limits, tab-leave detection, password change
        : Password reset tool, exam auto-open countdown
```

| Commit | Date | Change |
| --- | --- | --- |
| `f78252d` | 25 Nov 2026 | Scheduled exams open by themselves on the student's page (countdown + 5 s refresh) |
| `1e7c7f9` | 24 Nov 2026 | Experiments folder removed from the working tree |
| `eae2090` | 24 Nov 2026 | Password reset script, VS Code interpreter setting |
| `1e9be08` | 24 Nov 2026 | Attempt limits, tab-leave detection, password change, grading fixes |
| `7237afb` | 24 Nov 2026 | Parked quiz generator removed |
| `b316083` | 24 Nov 2026 | Crashed programs no longer sent to the dead Piston server |
| `4595ae7` | 24 Nov 2026 | TensorFlow made optional |
| `59207c1` | 11 Oct 2026 | Exam window, answer autosave and faculty-managed enrollment |
| `c4540a8` | 11 Oct 2026 | App data stored in SQLite instead of JSON files |
| `c1e6cbd` | 11 Oct 2026 | CMU keystroke verification notebook |
| `7bd19d5` | 10 Oct 2026 | UI redesign, auth/exam fixes, per-user verification |
| `288325d` | 28 Sep 2026 | LSTM sequence classifier replaces RF + SVM |

`git log --oneline` shows the full history.

---

## Project structure

```text
TrueTestAuth/
├── .devcontainer/devcontainer.json   Dev Container (Python 3.11 + g++)
├── .streamlit/config.toml            theme and server settings
├── .vscode/settings.json             use the project's .venv
├── frontend/index.html               browser component (tp_widget)
├── models/behavioral_auth_model_lstm/  profiles.json, lstm_model.keras, metadata.json (git-ignored)
├── data/truetestauth.db              created on first run (git-ignored)
├── app.py                            Streamlit app: pages, dispatcher, rules
├── data_manager.py                   SQLite persistence and rules
├── ml_model.py                       keystroke features and authentication
├── compiler.py                       C++ execution and grading
├── ui_components.py                  UI helpers
├── seed_demo.py                      demo data and starter model
├── reset_password.py                 admin password reset
├── requirements.txt                  Python dependencies
├── packages.txt                      system packages (g++)
├── .env.example                      environment template
└── README.md
```

```mermaid
flowchart LR
    app.py --> data_manager.py
    app.py --> ml_model.py
    app.py --> compiler.py
    app.py --> ui_components.py
    app.py --> FE[frontend/index.html]
    seed_demo.py --> data_manager.py
    seed_demo.py --> ml_model.py
    reset_password.py --> data_manager.py
```

---

## License

No `LICENSE` file is present, so the repository should be treated as **unlicensed** until one is added.

## Author

**Harsh Tripathi** — design, development and documentation.

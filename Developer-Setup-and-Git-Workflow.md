# Developer Setup & Git Workflow

*This page contains instructions for setting up the local development environment, resolving port conflicts, and our team's standard operating procedures (SOPs) for branching, code review, and automatic AWS deployment.*

---

## 1. Local Environment Setup

### Prerequisites
* **Python 3.12** (`python --version` or `python3.12 --version`)
* **Node 22** (`node --version`), used only to run the map and filter JavaScript tests. No npm packages are needed.
* **Git** (`git --version`)
* A **personal fork** of [`gcivil-nyu-org/team3-mon-fall26`](https://github.com/gcivil-nyu-org/team3-mon-fall26) under your GitHub account (remember to **uncheck** *"Copy the `main` branch only"* when creating your fork).

---

### Step 1: Clone & Configure Remotes (`origin` and `upstream`)

We follow the standard **Fork-and-Pull** convention:
* **`origin`** points to **your personal fork** (where you push your feature branches).
* **`upstream`** points to the **main team repository** (`gcivil-nyu-org/team3-mon-fall26`, where everyone pulls `develop` from and opens PRs into).

#### Option A: Cloning fresh (if you haven't cloned yet)
```bash
git clone https://github.com/<YOUR-GITHUB-USERNAME>/team3-mon-fall26.git
cd team3-mon-fall26
git remote add upstream https://github.com/gcivil-nyu-org/team3-mon-fall26.git
git fetch upstream
git checkout develop
```

#### Option B: If you already cloned the main team repo directly
If your local `origin` currently points to `gcivil-nyu-org/team3-mon-fall26`, run these two commands inside your project folder:
```bash
git remote rename origin upstream
git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/team3-mon-fall26.git
```

Verify your remotes with `git remote -v`:
```text
origin    https://github.com/<YOUR-GITHUB-USERNAME>/team3-mon-fall26.git (fetch)
origin    https://github.com/<YOUR-GITHUB-USERNAME>/team3-mon-fall26.git (push)
upstream  https://github.com/gcivil-nyu-org/team3-mon-fall26.git (fetch)
upstream  https://github.com/gcivil-nyu-org/team3-mon-fall26.git (push)
```

---

### Step 2: Virtual Environment (`venv`) & Dependencies

Always use an isolated virtual environment (`.venv`) so packages do not conflict with your system Python. `requirements-dev.txt` adds the tools CI uses: Black, flake8, coverage and Coveralls.

**macOS / Linux:**
```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt -r requirements-dev.txt
```

**Windows (PowerShell):**
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt -r requirements-dev.txt
```
*(Note for Windows: If PowerShell blocks script execution, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.)*

*(Already set up? Activate your `.venv` and run `python -m pip install -r requirements-dev.txt` once.)*

---

### Step 3: Local SQLite Database Migrations & Running the Server

Local development uses `config/settings.py` by default, which stores data in a local SQLite file (`db.sqlite3`).

1. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```
2. *(Optional)* **Create a local admin superuser:**
   ```bash
   python manage.py createsuperuser
   ```
3. **Start the local development server:**
   ```bash
   python manage.py runserver
   ```
4. Open **`http://127.0.0.1:8000/`** in your browser.
   * `/` — Landing page
   * `/login/` & `/register/` — Authentication flows
   * `/health/` — Liveness probe (`{"status": "ok"}`)
   * `/ready/` — Database readiness probe (`{"status": "ok"}`)

---

### Step 4: Resolving Port Conflicts (`Error: That port is already in use`)

If port `8000` is occupied by a previous terminal session or another service:

* **Quickest fix (run on an alternate port):**
  ```bash
  python manage.py runserver 8001
  ```
* **Stop the process occupying port `8000`:**
  * **macOS / Linux:**
    ```bash
    lsof -ti:8000 | xargs kill -9
    ```
  * **Windows (PowerShell):**
    ```powershell
    Get-NetTCPConnection -LocalPort 8000 | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
    ```

---

### Step 5: Running Local Checks & Test Suites

Before pushing any branch, run the same checks that Travis CI runs. **A PR fails CI if Black or flake8 finds a problem, or if coverage drops below 85%.**

```bash
# 1. Format the code, then check for lint errors
black .
flake8 .

# 2. Verify package dependencies and Django system checks
python -m pip check
python manage.py check

# 3. Ensure no model changes are missing migrations
python manage.py makemigrations --check --dry-run

# 4. Run the Django and infrastructure tests under coverage
coverage run manage.py test
coverage run --append -m unittest discover -s infra -p "test_*.py"
coverage report --fail-under=85

# 5. Run the map and filter JavaScript tests
node --test events/js/explore.test.cjs events/js/lookahead-select.test.cjs
```

* **`black .`** rewrites your files to fix formatting, so review and stage those changes before committing.
* **`flake8 .`** only reports problems, so you fix those by hand.
* **Both use a 120-column limit.** The settings are in `pyproject.toml` and `.flake8`, so you don't need to pass any options.
* **CI also checks the deployment hook syntax,** so you don't need to run that locally.

---

### Step 6: Note on AWS Deployment Keys & Production Database

* **No local AWS keys are needed for normal development:** Automatic deployments from `develop` to AWS Elastic Beanstalk authenticate using **keyless GitHub OIDC** (`nyc-active-github-deploy` IAM role).
* **Never commit secrets or local state:** `.env*`, `db.sqlite3`, `.venv/`, `.pem`, and `.key` files are strictly excluded via `.gitignore` and blocked by our CI bundler check (`infra/deploy_ci.py`).
* **Production vs. Local Settings:**
  * **Local:** Uses `config.settings` with `db.sqlite3`.
  * **AWS Production (`https://dgaeptdmd25z5.cloudfront.net/`):** Uses `config.production` with PostgreSQL 16 (`127.0.0.1:5432` over TLS) and hourly encrypted S3 backups. See [`docs/deployment.md`](https://github.com/gcivil-nyu-org/team3-mon-fall26/blob/develop/docs/deployment.md) and [`docs/cost-controls.md`](https://github.com/gcivil-nyu-org/team3-mon-fall26/blob/develop/docs/cost-controls.md) for full details.

---

## 2. Git Branching & Pull Request Rules

### Branch Architecture
| Branch | Purpose | Deployment Behavior |
| :--- | :--- | :--- |
| **`main`** | Stable milestone / release branch | Updated from `develop` at sprint milestones |
| **`develop`** | Primary integration branch | Every push / merged PR runs tests and **auto-deploys to AWS** |
| **Feature branches** | Individual task work (on your personal fork) | Runs CI test suite on PRs; **does not** deploy until merged into `develop` |

### Branch Naming Conventions
Always branch off the latest `upstream/develop` and use a descriptive name:
* `feature/<short-description>` *(e.g., `feature/event-creation-form`)*
* `fix/<short-description>` *(e.g., `fix/login-redirect`)*
* `docs/<short-description>` *(e.g., `docs/epic3-sequence-diagrams`)*
* `<name>-<feature>` *(e.g., `derah-login`, `ivan-parks-ingestion`)*

---

### Standard Daily Workflow (Step-by-Step)

#### 1. Sync your local `develop` with the main team repository (`upstream`)
```bash
git checkout develop
git pull upstream develop
```
*(Optional: run `git push origin develop` to keep your fork's `develop` branch on GitHub synced as well.)*

#### 2. Create a new feature branch for your task
```bash
git checkout -b feature/your-task-name
```

#### 3. Make changes, run checks, and commit
Run `black .` and `flake8 .` on **every branch** before committing, along with the tests (see [Step 5](#step-5-running-local-checks--test-suites) for the full list). Keep commits focused and write clear, imperative commit messages:
```bash
black .
flake8 .
python manage.py test
git status
git add <files>
git commit -m "Add event creation view and form validation"
```
*(Double-check `git status` before committing to ensure you never stage `db.sqlite3`, `.env`, or temporary scratch files.)*

#### 4. Push your feature branch to your personal fork (`origin`)
```bash
git push -u origin feature/your-task-name
```

#### 5. Open a Pull Request into `develop`
1. Go to [`https://github.com/gcivil-nyu-org/team3-mon-fall26/pulls`](https://github.com/gcivil-nyu-org/team3-mon-fall26/pulls) and click **New pull request** (or click the **Compare & pull request** banner on your fork).
2. Verify the branch selectors at the top:
   * **base repository:** `gcivil-nyu-org/team3-mon-fall26` | **base:** `develop` *(⚠️ Make sure this is `develop`, NOT `main`!)*
   * **head repository:** `<YOUR-GITHUB-USERNAME>/team3-mon-fall26` | **compare:** `feature/your-task-name`
3. Link the relevant ZenHub / GitHub Issue in your PR description and summarize what changed and how to test it.

---

### PR Review & Merge SOPs

1. **Automated CI Gates:** every PR targeting `develop` triggers two pipelines, and **both must be green** before merging.
   * **Travis CI (`.travis.yml`):** Black, flake8, `pip check`, `manage.py check`, `makemigrations --check`, Django and `infra` tests under coverage (85% minimum), JavaScript tests, and hook syntax checks. Coverage is reported to Coveralls.
   * **GitHub Actions (`Test and deploy develop`, `.github/workflows/deploy-develop.yml`):** the same checks except Black, flake8 and coverage. This pipeline also handles the deployment after merge.
   * **If Black or flake8 fails,** update your branch from `upstream/develop`, run `black .` and `flake8 .`, fix anything reported, then commit and push.
2. **Database Migration Safety:**
   * Because AWS auto-rollback restores the previous code version without reversing schema migrations, ensure any new database migrations are backwards-compatible.
3. **Peer Review:**
   * At least **1 teammate** should review and approve the PR before merging into `develop`.
4. **Automatic AWS Deployment After Merge:**
   * Once merged into `develop`, the `deploy` job in GitHub Actions automatically packages the commit, checks the team's \$15 monthly AWS budget guard, deploys to Elastic Beanstalk, runs `migrate` + `collectstatic` (with automatic pre/post-migration S3 PostgreSQL backups), and verifies that `/`, `/health/`, and `/ready/` return `HTTP 200` over HTTPS at `https://dgaeptdmd25z5.cloudfront.net/`.
5. **Post-Merge Cleanup:**
   After your PR is merged, clean up your local feature branch:
   ```bash
   git checkout develop
   git pull upstream develop
   git branch -d feature/your-task-name
   ```

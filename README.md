# Capstone

> Project name and a one-sentence description will be added once we choose our idea.

## Team

- Pradnya: Project Manager (PM)
- Clarizza Revalentina Setiawan
- Anjelin Ligiana Nainggolan

## How we work

The short version: **the PM creates and assigns an issue, you work on it in a branch, and you open a pull request (PR) that closes the issue.**

### Step by step: from task to merge

1. **Get a task.** The PM creates an issue and assigns it to you. You get a GitHub notification when you are assigned. Tasks are tracked on our board:
   https://github.com/users/Pradz7/projects/1
2. **Start it.** Move the card to **In Progress** on the board.
3. **Create a branch from an up-to-date `main`:**
   ```bash
   git switch main
   git pull
   git switch -c feat/short-description
   ```
4. **Work and commit** in small steps:
   ```bash
   git add .
   git commit -m "feat: add login form"
   ```
5. **Push your branch:**
   ```bash
   git push -u origin feat/short-description
   ```
6. **Open a pull request** on GitHub (a "Compare & pull request" button appears after you push). Then:
   - Set the title in the required format (see "Pull request rules" below).
   - Fill in the template: what changed and how you tested it.
   - Write `Closes #<issue number>` in the description, for example `Closes #12`.
7. **Wait for the automatic checks** (see below). Fix anything that fails by pushing more commits to the same branch.
8. **Read the CodeRabbit comments** and fix real problems it finds.
9. **Merge** the PR once the required checks pass. The issue closes by itself, the card moves to **Done**, and the branch is deleted.

If you are stuck at any step, comment on your issue and mention the PM.

### Tasks and the board

- All work is tracked as **issues**. **The PM creates and assigns them.**
- Columns: **Backlog → Ready → In Progress → In review → Done**.
- New issues start in **Backlog**. The PM moves an issue to **Ready** when it is clear and can be started.
- You move your own card from **Ready** to **In Progress** when you start.
- **In review** and **Done** are set automatically when you open and merge your PR.
- One issue should take a few days at most. If it is bigger, ask the PM to split it.
- If a task is unclear or blocked, comment on the issue and mention the PM.

### Branch rules

- Never push directly to `main`. Always work in a branch.
- Branch name format: `type/short-description`, in lowercase with hyphens.
  - `feat/login-page`
  - `fix/camera-crash`
  - `docs/report-outline`
- Branches are deleted automatically after the PR is merged.

### Pull request rules

- Every PR must be linked to an issue. Put `Closes #<issue number>` in the description.
- No issue means no PR. If you find new work, ask the PM to create an issue first.
- The PR title must follow this format: `type: short summary in lowercase`
  - Allowed types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `style`, `perf`
  - Example: `feat: add login page`
  - With a scope: `fix(api): handle empty response`
- Keep PRs small. A small PR is easier to review and safer to merge.

### Automatic checks

When you open a PR, these run by themselves:

- **gitleaks** (required): scans for passwords and API keys that were committed by accident. It must pass.
- **check-title** (required): checks the PR title format. It must pass.
- **CodeRabbit** (not required): a bot that reviews your PR for bugs and security problems. It does not block merging, but read its comments before you merge.
- **Labels** (`docs`, `frontend`, `backend`, `ci`) are added automatically based on the files you changed.

If a required check fails, open the failed check from the PR page to see why, fix it, and push again.

### Review and merge

- For now, a PR can be merged when the required checks pass and you have read the CodeRabbit comments.
- Once all members have joined the repository, every PR will need 1 approval from a teammate.

### Secrets

- Never commit `.env` files, API keys, tokens, or passwords.
- Keep secrets in a local `.env` file (it must be listed in `.gitignore`) and share a `.env.example` with the variable names but no real values.
- If you commit a secret by mistake, **tell the team right away** and replace that key. Deleting the commit is not enough, because the key must be treated as leaked.

### Communication

- Quick questions: the team group chat.
- Important decisions: write them in the related issue or in the `docs/` folder, so they are not lost in the chat.
- Weekly meeting: (day and time to be decided), 30 minutes. We cover what is done, what is next, and what is blocked.

## Running the project

(To be added once we choose our tech stack.)

## Folder structure

(To be added once we choose our tech stack.)

## Important dates

- (Dates from the faculty: proposal, progress review, final defense)

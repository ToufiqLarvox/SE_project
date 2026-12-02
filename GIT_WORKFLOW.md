# Git Workflow

The project report requires a central GitHub repository, individual feature branches, clear commits, regular pulls, reviewed merges, and evidence of contributions from all group members.

## Branches
- `main`: primary integration branch; keep stable.
- `development`: shared integration branch for ongoing work.
- `feature/<short-task-name>`: one branch per feature or assigned task.
- `fix/<short-bug-name>`: bug fixes when needed.

## Suggested feature branches
- `feature/user-management`
- `feature/weather-alerts`
- `feature/trip-management`
- `feature/sos`
- `feature/fishing-rules`
- `feature/catch-listing`
- `feature/live-bidding`
- `feature/payment`
- `feature/catch-records`
- `feature/ui-wireframes`
- `feature/documentation`
- `feature/testing`

Create only the branches that match work actually assigned by the team.

## Typical workflow

```bash
git clone https://github.com/ToufiqLarvox/SE_project.git
cd SE_project
git switch development
git pull origin development
git switch -c feature/your-task
# make your changes
git add .
git commit -m "Add: describe your change"
git push -u origin feature/your-task
```

Then open a Pull Request targeting `development`. Review and test before merging. Merge `development` into `main` only when the team approves a stable milestone.

## Safety rules
- Never commit passwords, API keys, access tokens or `.env` files.
- Do not use force-push on shared branches.
- Pull the latest shared changes before starting work.
- Use meaningful commit messages.
- Do not merge unreviewed work into `main`.

# Daily News Briefing app

This app is a simple project that sends a daily news brief via email. The project will be scheduled to be executed every day at a selected hour.

## What you’ll learn
- Local dev setup (WSL2/Mac/Linux), Python environments, and dependency management with UV
- Working with external APIs + error handling
- Secrets management with `.env` (no secrets in git)
- Testing with pytest
- Code quality automation (pre-commit, Ruff, Black)
- CI with GitHub Actions
- Scheduled execution (cron/serverless)
- Optional: storing articles in Supabase and de-duplicating content
- Optional: setting up basic infrastructure for code execution in production

## Getting started
#### Fork and clone the repository
**For contributors:** Fork the repository on GitHub first, then clone your fork:
```bash
git clone https://github.com/YOUR_USERNAME/daily_news_brief.git
cd daily_news_brief
```

#### Dev environment
To make it easier to work and maximize compatibility with all the packages, dependencies and all the development tools, it is heavily recommended to work either in Linux or Mac OS. If you have a Windows machine, install WSL2 and work there. For more information on WSL2 installation check [How to install Linux on Windows with WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

#### Package manager
Install UV. This project is written in Python, and the selected package manager is UV. Uv is an ultra-fast python package manager. More info and installation at [Astral UV](https://docs.astral.sh/uv/).

After installing UV, initialize the project and install dependencies:
```bash
uv sync
```

Remember that any dependency MUST be installed using UV:
```bash
uv add some-dependency
```
Or a dev dependency:
```bash
uv add --dev some-dev-dependency
```

And any command must be run using UV run, so that UV selects the correct virtual environment and executes the command.
```bash
uv run some-command
```

#### Configuration
Copy the example env file and fill in your values:
```bash
cp .env.example .env
```

#### Running the app
Make a quick test to check if everything is working. This command will be used to test the app throughout the development:
```bash
uv run python app/main.py
```

#### News API
To get the news, one or more news provider must be selected. The goal of this app is to have a simple briefing app, so it is important to stay under the free tier of any of the selected APIs. Some might need signup to use the APIs.

A list of available news APIs are:
- News API — https://newsapi.org/
- NewsAPI.ai — https://newsapi.ai/
- TheNewsAPI — https://www.thenewsapi.com/
- Newsdata.io — https://newsdata.io/
- Hacker News — https://news.ycombinator.com/ (can be used via public endpoints)

Keep in mind that any API key MUST NOT be hardcoded in the code NOR committed to the version control system (GitHub).

## Development Tools
The repo has already some tools setup for a smooth development experience. The tools are listed below.

### Pre-commit Hooks
Pre-commit hooks automatically check code quality before each commit. Before using, install with:
```bash
uv run pre-commit install
```

Hooks include trailing whitespace removal, YAML validation, Black formatting, and Ruff linting. Run manually with:
```bash
uv run pre-commit run --all-files
```

### CI Pipeline
GitHub Actions automatically runs on every push and pull request:
1. **Format check** - Validates Black formatting
2. **Lint** - Runs Ruff to catch code issues
3. **Tests** - Executes pytest suite

All checks must pass before merging.

## Development Workflow
### MVP checklist
- ⬜ Clone the repo.
- ⬜ Install UV and sync the project.
- ⬜ Choose one (or more) news provider API.
- ⬜ Use `.env` for all secrets/config
- ⬜ Write a function that retrieves the top news of a selected topic.
- ⬜ Add logging so runs are debuggable.
- ⬜ Test the function.
- ⬜ Improve the function to take a topic or list of topics and retrieve the related topics' news list.
- ⬜ Write a function to send the list via email. Use **smtplib** or a helper library, such as **yagmail**. Remember NO variables in code nor the repo. All should be included in your **local .env**.
- ⬜ Test the functionality.

### Advanced Features
- ⬜ [Advanced] Setup a [Supabase](https://supabase.com/) account.
- ⬜ [Advanced] Create a database in Supabase with at least these fields: an article identifier (like canonical URL) or similar, a date, the title, the content, keywords, source and content_hash. Any other relevant field should be included as well.
- ⬜ [Advanced] Create a function that will store the news in the Supabase database. The news stored should NOT be repeated.
- ⬜ [Advanced] Improve the news articles retrieval by avoiding duplicated news. Use the database for this.

### Deployment
- ⬜ [Advanced] Deploy the app. WILL BE EVALUATED which option we will be using: Supabase Cron, GH Actions cron or AWS Lambda.

## Contributing

All contributions must be submitted via pull request:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes
4. Run pre-commit hooks: `uv run pre-commit run --all-files`
5. Run tests: `uv run pytest`
6. Commit your changes with clear messages
7. Push to your fork: `git push origin feature/your-feature`
8. Open a pull request against the `main` branch

Pull requests will automatically trigger CI checks. All checks must pass before the PR can be merged.

## Usage
* git pre-commit hook
  ```bash
  git config hooks.gitleaks true
  ```
* CI/CD
  * See `meetup_bot/.github/workflows/main.yml`
* Manual run
  ```bash
  # set env vars
  export GITLEAKS_CONFIG=$(pwd)/gitleaks.toml         # precedence: --config, env var, --source, default config
  export GITLEAKS_REPORT=$(pwd)/gitleaks_report.json

  # bash completion
  gitleaks completion bash >> ~/.gitleaks.bash
  echo ". ~/.gitleaks.bash" >> ~/.bashrc

  # scan local directories for secrets
  gitleaks detect --no-git

  # run w/report
  gitleaks detect -r $GITLEAKS_REPORT                 # generate json report (default)
  ```
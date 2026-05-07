
Globální konfigurace typicky leží v `/etc/gitlab/gitlab.rb`.
> Reload konfigurace pak pomocí `gitlab-ctl reconfigure`

GitLab runners a jejich konfigurace pak patří do `/etc/gitlab-runner/config.toml`.
> Reload runner konfigurací pak pomocí `systemctl restart gitlab-runner`

# GitLab runners

Typická konfigurace na serveru pro dva runnery může vypadat například takto:

```toml
concurrent = 4
check_interval = 0
connection_max_age = "15m0s"
shutdown_timeout = 0

[session_server]
  session_timeout = 1800

# prvni runner
[[runners]]
  name = "shell"
  url = "https://example.com"
  id = 3
  token = "*******************************"
  executor = "shell"
  tags = ["shell", "linux"]
  run_untagged = false
  locked = false
  protected = false
  output_limit = 102400

  [runners.cache]
    MaxUploadedArchiveSize = 0

# druhy runner pouzivajici systemovy docker
[[runners]]
  name = "docker"
  url = "https://example.com"
  id = 4
  token = "*******************************"
  executor = "docker"
  tags = ["docker", "linux", "python"]
  run_untagged = true
  locked = false
  protected = false
  output_limit = 102400

  [runners.cache]
    MaxUploadedArchiveSize = 0

  [runners.docker]
    tls_verify = false
    image = "alpine:3.20"
    pull_policy = "if-not-present"
    privileged = false
    disable_entrypoint_overwrite = false
    oom_kill_disable = false
    shm_size = 0
    volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
```

# GitHub to GitLab sync

**První**
```bash
git clone --mirror git@github.com:org/repo.git
cd repo.git
git remote add gitlab git@gitlab.internal:group/repo.git
git push --mirror gitlab
```

**Opakovaný sync**
```bash
git remote update --prune
git push --mirror gitlab
```

**Nebo simple skriptem**
```bash
#!/bin/bash
set -euo pipefail

WORKDIR="/srv/git-mirrors/repo.git"
GITHUB_URL="git@github.com:org/repo.git"
GITLAB_URL="git@gitlab.internal:group/repo.git"

if [ ! -d "$WORKDIR" ]; then
  git clone --mirror "$GITHUB_URL" "$WORKDIR"
fi

cd "$WORKDIR"
git remote update --prune
git push --mirror "$GITLAB_URL"
```

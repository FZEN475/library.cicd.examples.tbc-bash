# tbc-bash

Пример проверки и тестирования bash скриптов.

---

## Description

Используемые Gitlab CI Template:

| Name                    | Module             | URL                                       |
|-------------------------|--------------------|-------------------------------------------|
| `to-be-continuous/bash` | `gitlab-ci-bash`   | https://gitlab.com/to-be-continuous/bash  |

Отчёт по анализу работы [tbc-docker](./tbc-bash.md) и пояснения к [inputs](./.gitlab-ci.bash-example.yml).


| Stage    | Utility / Implementation                             | Notes           |
|----------|------------------------------------------------------|-----------------|
| `build`  | [ShellCheck](https://github.com/koalaman/shellcheck) | bash-shellcheck |
| `build`  | [bats](https://hub.docker.com/r/bats/bats)           | bash-bats       |
| `build`  | [bashcov](https://github.com/infertux/bashcov)       | bash-bats       |
---


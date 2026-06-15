
### stages

```yaml
stages:
  - build                                # # bash-shellcheck, bash-bats
```

### extends

```yaml
extends:
  .bash-base:
    bash-shellcheck:
    bash-bats:
```

### variables
```yaml
variables:
  # default production ref name (pattern)
  PROD_REF: '/^(master|main)$/'
  # default integration ref name (pattern)
  INTEG_REF: '/^develop$/'
```

### workflow.rules

```yaml
.tbc-workflow-rules:

  # 1. Не запускать pipeline для обратных MR
  # (если source-ветка = prod или integration)
  skip-back-merge:
    - MR из prod или integration → pipeline не запускается

  # 2. Предпочесть MR pipeline вместо branch pipeline
  # Условия:
  # - это commit в ветку
  # - для ветки уже есть открытый MR
  # - ветка НЕ prod и НЕ integration
  prefer-mr-pipeline:
    - тогда branch pipeline отключается

  # 3. (Альтернатива) Предпочесть branch pipeline
  # Если используется это правило — MR pipeline отключается
  prefer-branch-pipeline:
    - любой MR → pipeline не запускается

  # 4. Расширенный skip CI через commit message
  # Формат:
  # [skip ci on <scope1,scope2,...>]
  #
  # Где scope:
  # - tag      → пропуск для тегов
  # - branch   → пропуск для branch pipeline
  # - mr       → пропуск для MR pipeline
  # - default  → пропуск для default branch
  # - prod     → пропуск для prod
  # - integ    → пропуск для integration
  # - dev      → пропуск для всех, кроме prod и integration
  extended-skip-ci:
    - если commit message содержит соответствующий scope → pipeline не запускается
```

### .test-policy
Правила применения тестирования
```yaml
.test-policy:

  # 1. Всегда запускать тесты автоматически (и падать при ошибке), если:
  - это tag
  - ADAPTIVE_PIPELINE_DISABLED == "true"
  - ветка = prod или integration

  # 2. Ранний этап разработки (dev-ветка без MR)
  - нет MR и нет открытых MR для ветки
    → запуск вручную (manual)
    → падение не влияет (allow_failure=true)

  # 3. Draft MR
  - MR с заголовком "Draft: ...":
    → запускается автоматически
    → падение не влияет (allow_failure=true)

  # 4. Обычный (готовый) MR
  - всё остальное
    → запускается автоматически
    → падение критично (pipeline падает)
```


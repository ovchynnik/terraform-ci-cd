# Terraform CI/CD Template

GitLab CI/CD шаблон validate → plan → manual apply. Не містить інфраструктури чи credentials. GitHub Actions буде окремим наступним етапом.

## Використання

Скопіюйте `tf-pipeline.yml` до власного репозиторію як `.gitlab-ci.yml` або підключіть шаблон за перевіреним commit SHA. Використовується Terraform 1.17.3 (зафіксована версія). Validate не підключає backend. Plan і apply — ручні jobs на protected default branch. План зберігається одну годину, доступ до артефакту обмежено maintainer; план усе одно може містити секрети. Налаштуйте приватний GitLab-проєкт, protected branch, protected environment, trusted runner і protected/masked variables (де підтримується), окремі права для plan/apply. Не запускайте untrusted MR з доступом до секретів. Забезпечте backend locking і перевірте сумісність GitLab `artifacts:access` зі своєю версією. Не вмикайте автоматичний apply.

## Локальна перевірка

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

Ці команди виконуються в репозиторії з Terraform-конфігурацією, не у шаблоні. GitLab CI Lint і виконання jobs перевіряються окремо на цільовій платформі.

## Перевірки

Перед застосуванням перевіряйте конфігурацію у власному тестовому середовищі. Див. `SECURITY.md`. GitHub Actions ще не налаштовано.

## CI and license

GitHub Actions runs static checks and available local tests on push and pull requests. No live deployment or credentials are required. See `LICENSE` for license terms.

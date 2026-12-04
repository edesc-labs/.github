# .github

Общие файлы организации [edesc-labs](https://github.com/edesc-labs). Применяются ко всем репозиториям, где нет локальных аналогов.

## Структура

| Путь | Назначение |
|---|---|
| `profile/README.md` | Профиль организации |
| `ISSUE_TEMPLATE/` | Шаблоны issue: баг, задача, инфраструктура |
| `PULL_REQUEST_TEMPLATE.md` | Шаблон pull request |
| `CONTRIBUTING.md` | Правила контрибуции |
| `SECURITY.md` | Политика раскрытия уязвимостей |
| `CODE_OF_CONDUCT.md` | Кодекс поведения |
| `CODEOWNERS` | Владельцы этого репозитория |

Локальный файл в репозитории имеет приоритет над организационным.

## Дорожная карта

1. ✅ Шаблоны и профиль.
2. ⬜ Rulesets: защита `main` (ревью, запрет force-push, required checks).
3. ⬜ Reusable workflows (`workflow_call`): lint/test по стекам, Docker/compose, сборка документации.
4. ⬜ Self-hosted runners в контуре VPN.
5. ⬜ IaC-репозиторий контура (Terraform/OpenTofu).
6. ⬜ Синхронизация лейблов организации.

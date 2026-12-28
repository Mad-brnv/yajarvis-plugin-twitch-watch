# Публикация Twitch Watch на GitHub

Пошаговая памятка по публикации репозитория и релиза.

## 1. Репозиторий

Создай **публичный** репозиторий `yajarvis-plugin-twitch-watch` и загрузи в него все файлы проекта:

```text
README.md              # главная страница репозитория
PLUGIN_PAGE.md         # текст для страницы каталога / сайта
LICENSE                # MIT
CHANGELOG.md           # история версий
RELEASE_NOTES.md       # описание релиза (используется workflow)
GITHUB_UPLOAD.md       # эта памятка
plugin.json            # метаданные плагина
main.lua               # исходный код плагина
docs/TECHNICAL.md      # техническое описание
release/jarvis-plugin.zip  # архив для установки (asset релиза)
.github/workflows/publish-release.yml  # авто-публикация релиза
```

## 2. Метаданные репозитория

В настройках репозитория (или через `gh repo edit`):

- **Description:** `Плагин YaJarvis: следит за Twitch-каналами и сообщает об эфирах голосом и в Telegram.`
- **Topics:** `yajarvis-plugin`, `yajarvis-info`, `yajarvis`, `twitch`, `lua`, `gemini`, `ai-generated`

Topics `yajarvis-plugin` и `yajarvis-info` нужны, чтобы каталог YaJarvis мог обнаружить плагин.

## 3. Релиз

Релиз создаётся автоматически при пуше тега вида `v1.3.0`:

```bash
git tag v1.3.0
git push origin v1.3.0
```

Workflow `.github/workflows/publish-release.yml`:

1. Проверяет, что `release/jarvis-plugin.zip` существует и содержит `plugin.json` и `main.lua` в корне.
2. Создаёт GitHub Release с заголовком `Twitch Watch 1.3.0` и описанием из `RELEASE_NOTES.md` (либо обновляет существующий релиз).
3. Прикрепляет `release/jarvis-plugin.zip` как asset релиза.

Если workflow не может создать релиз, проверь **Settings → Actions → General → Workflow permissions** и разреши Actions запись в репозиторий (`Read and write permissions`).

Релиз можно запустить и вручную: **Actions → Publish YaJarvis plugin release → Run workflow**, указав тег.

## 4. Что куда загружать

| Что | Куда |
|---|---|
| Исходники и документация | корень репозитория (ветка `main`) |
| Архив для установки YaJarvis | asset GitHub Release `jarvis-plugin.zip` (берётся из `release/jarvis-plugin.zip`) |
| Текст главной страницы | `README.md` — главная страница репозитория |
| Текст для каталога / сайта | `PLUGIN_PAGE.md` |
| Описание релиза | `RELEASE_NOTES.md` |

Внутри `jarvis-plugin.zip` файлы `plugin.json` и `main.lua` лежат непосредственно в корне архива.

## 5. Безопасность

Не загружай в GitHub Twitch Client Secret, Gemini API-ключи, OAuth-токены или пользовательские настройки. Они должны оставаться только в настройках установленного плагина. Файлы `.env`, `.env.*`, `secrets.json` и `*.log` уже добавлены в `.gitignore`.

## 6. Отметка о генерации ИИ

Проект создан с использованием генеративного ИИ. Отметка размещена в `README.md` (бейдж и раздел), в `PLUGIN_PAGE.md` и в `RELEASE_NOTES.md`, а также в Topics репозитория (`ai-generated`).

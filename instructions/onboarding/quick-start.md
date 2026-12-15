# Onboarding: Quick Start

## Когда применять

- Нужно подключить единый каталог агентских инструкций к новому локальному репозиторию.
- Нужно быстро стартовать без копирования большого объема правил.

## Когда не применять

- Если репозиторий уже использует этот каталог и контракт подключения не меняется.

## MUST

- Выбрать схему подключения: local pointer как portable default либо global pointer при проверенном native host loading. В обоих случаях проверить canonical root и применить optional local override после central stack.
- Для local схемы создать `AGENTS.md` по consumer template и указать источник, например `$env:AGENTS_ROOT\AGENTS.md`. Global-only не требует дублирующего local pointer, но не гарантирует загрузку на другом host/CI.
- Если нужны проектные уточнения, добавлять только `AGENTS.override.md` как дополнительные локальные инструкции поверх central stack; этот файл не заменяет central `AGENTS.md` и может только ужесточать `MUST`.
- Проверить фактическую загрузку выбранной схемы и содержимое установленного local/global pointer, а не только template в репозитории. Pointer направляет к owner выбора QUEST-формы и не закрепляет expanded для всех задач; существующие локальные сведения и личные pointers сохраняются, центральные правила не копируются.
- Для `QUEST`-задач сохранять рабочие spec-файлы в локальном `./specs/` репозитория-потребителя.
- Для QUEST выбирать central `_template-small.md` либо `_template.md` в `templates/specs/` по `quest-governance.md`; рабочие specs остаются локальными.
- Для repo-specific SDK/runtime/browser/native dependencies создать проверяемый local-environment preflight по central contract, не скрыто устанавливая toolchain.

## SHOULD

- Добавлять краткое описание профиля по умолчанию только при наличии применимого триггера по routing-matrix.
- Проверять актуальность ссылок при обновлении центрального каталога.
- Если creative/human-experience задачи должны загружать полный `creator-vibe`, устанавливать его отдельно через системный `skill-installer` с pinned upstream commit; отсутствие полного skill не ломает lightweight central owner.

## MAY

- Добавлять локальные команды проекта в `AGENTS.override.md`, если они не конфликтуют с центральными MUST.

## Команды

```powershell
# Рекомендуемые переменные пути каталога инструкций
$env:AGENTS_ROOT = "C:\path\to\agents-catalog"
# или
$env:AGENTS_ROOT = "/path/to/agents-catalog"

# 1) Для portable схемы создать local AGENTS.md; для verified global-only проверить host loading
# 2) При необходимости создать AGENTS.override.md
# 3) Для QUEST выбрать central template по риску задачи
# 4) Проверить, что ссылки на центральный каталог валидны
# 5) Проверить среду по templates/codex/local-environment/README.md;
#    точные read-only commands и local-environment actions задать в consumer-проекте

# 6) Опционально установить полный external creator-vibe
python "$env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py" `
  --repo bish-x/creator-vibe `
  --path . `
  --ref 58642d69fafc5768627ed16215723c19198c4b4b `
  --name creator-vibe
```

## 2) Пример быстрого подключения из внешнего репозитория

```powershell
git clone https://github.com/<owner>/<repo>.git .agents-catalog
$env:AGENTS_ROOT = "$PWD\.agents-catalog"
```

Для local схемы в `AGENTS.md` укажите `<AGENTS_ROOT>\AGENTS.md`.
Для `QUEST`-workflow агент создаёт итоговую спецификацию в локальном `.\specs\`, а canonical template выбранной формы берёт из `<AGENTS_ROOT>\templates\specs\`.
Если нужен локальный `AGENTS.override.md`, применять его только после central stack как дополнительные локальные инструкции поверх него.

## Навыки из одной ревизии

Выберите тег или SHA, содержащий выбранные навыки. В чистом клоне выполните `git switch --detach <тег-или-SHA>`. Для установки из ZIP скачайте архив этой ревизии и распакуйте его. Откройте папку, где лежат `AGENTS.md` и `.agents/`. Укажите путь к этому каталогу в указателе проекта либо используйте проверенный глобальный указатель. Для обновления или отката выбирайте соответствующую ревизию каталога вместе с её навыками.

В корне клона Codex и Gemini CLI обнаруживают папки под `.agents/skills` в поддерживаемом доверенном рабочем пространстве. Для работы **в других репозиториях** установите их в пользовательскую область клиента. Ниже пример первой установки из корня клона или распакованного ZIP.

```powershell
# Для Codex и Gemini CLI. Для локального Claude Code укажите .claude/skills.
$skillsRoot = Join-Path ([Environment]::GetFolderPath('UserProfile')) '.agents/skills'
$names = 'connect-agent-instructions', 'agent-handoff', 'coordinate-work'  # Для установки одного оставьте его имя.
$required = @{
    'connect-agent-instructions' = @('SKILL.md')
    'agent-handoff' = @('SKILL.md', 'assets/handoff.md')
    'coordinate-work' = @('SKILL.md')
}

$expectedHashes = @{}
$verifyCopy = {
    param($name, $directory)
    # Локальная политика Codex может менять вызов навыка даже при совпадающем SKILL.md.
    $metadata = Join-Path $directory 'agents/openai.yaml'
    if ('agents/openai.yaml' -notin $required[$name] -and (Test-Path -LiteralPath $metadata -ErrorAction Stop)) {
        throw "Локальный файл $metadata не входит в комплект навыка. Сохраните настройки перед обновлением."
    }
    foreach ($file in $required[$name]) {
        $local = Join-Path $directory $file
        if (!(Test-Path -LiteralPath $local -PathType Leaf -ErrorAction Stop)) {
            throw "Неполная копия. Проверьте $local"
        }
        $actual = (Get-FileHash -LiteralPath $local -ErrorAction Stop).Hash
        if ($actual -ne $expectedHashes["$name/$file"]) {
            throw "Содержимое $local отличается от выбранной ревизии."
        }
    }
}

# Проверить всю выборку до создания первой папки.
$pending = foreach ($name in $names) {
    if (!$required.ContainsKey($name)) { throw "Неизвестное имя навыка: $name" }
    foreach ($file in $required[$name]) {
        $source = ".agents/skills/$name/$file"
        if (!(Test-Path -LiteralPath $source -PathType Leaf -ErrorAction Stop)) {
            throw "В выбранной версии отсутствует $name/$file"
        }
        $expectedHashes["$name/$file"] = (Get-FileHash -LiteralPath $source -ErrorAction Stop).Hash
    }
    $destination = Join-Path $skillsRoot $name
    if (Test-Path -LiteralPath $destination -ErrorAction Stop) {
        & $verifyCopy $name $destination
        Write-Host "Уже установлен $name"
    } else {
        $name
    }
}

if ($pending) {
    New-Item -ItemType Directory -Force -Path $skillsRoot -ErrorAction Stop | Out-Null
    $stage = Join-Path (Split-Path -Parent $skillsRoot) ("install-" + [guid]::NewGuid())
    New-Item -ItemType Directory -Path $stage -ErrorAction Stop | Out-Null
    try {
        foreach ($name in $pending) {
            foreach ($file in $required[$name]) {
                $target = Join-Path $stage "$name/$file"
                $folder = Split-Path -Parent $target
                New-Item -ItemType Directory -Force -Path $folder -ErrorAction Stop | Out-Null
                Copy-Item -LiteralPath ".agents/skills/$name/$file" -Destination $target -ErrorAction Stop
            }
        }
        # За время копирования другой процесс мог изменить уже установленные файлы.
        foreach ($name in $names) {
            $parent = if ($name -in $pending) { $stage } else { $skillsRoot }
            & $verifyCopy $name (Join-Path $parent $name)
        }
        foreach ($name in $pending) {
            [IO.Directory]::Move((Join-Path $stage $name), (Join-Path $skillsRoot $name))
            Write-Host "Установлен $name"
        }
        foreach ($name in $names) {
            & $verifyCopy $name (Join-Path $skillsRoot $name)
        }
    }
    finally {
        Remove-Item -LiteralPath $stage -Recurse -Force -ErrorAction Stop
    }
}
```

До первой записи скрипт проверяет все выбранные навыки. Если в установленной копии обязательный файл отличается или отсутствует, установка остановится. Скрипт также остановится, если найдёт локальный `agents/openai.yaml`, который не входит в комплект навыка. Этот файл может менять правила вызова навыка. Чтобы сохранить свою версию и установить остальные навыки, исключите её имя из `$names`.

Скрипт готовит все копии, затем переносит папки по одной. Если перенос прервался, уже установленные навыки перечислены в выводе. Устраните причину ошибки и повторите запуск. Скрипт пропустит совпадающие копии и сохранит папку, которую успел создать другой процесс.

При ручной установке копируйте каждую выбранную папку в пользовательский каталог навыков, если папка с таким именем там отсутствует. Если имя уже занято, перед обновлением сравните файлы и сохраните свои изменения. Сохраняйте `assets` вместе с `agent-handoff/SKILL.md`.

### Проверка установленных навыков

Откройте новую сессию в репозитории продукта. В Codex выполните только команды для установленных навыков. Для других клиентов выберите навык штатным способом или передайте его текст.

| Команда в Codex | Ожидаемый результат |
| --- | --- |
| `$connect-agent-instructions Проверь подключение, приведи одно центральное и одно локальное правило` | Агент показывает путь к каталогу и применимые правила. Если локального правила нет, он сообщает об этом. |
| `$agent-handoff Подготовь в этом чате поручение на проверку README` | В чате появляется текст поручения. Агент никому его не отправляет. |
| `$coordinate-work Включи режим координатора` | Если инструмент ещё не выбран, координатор спрашивает, где вести работу. |

Убедитесь, что фактический вход ведёт к центральному каталогу и сохраняет действующие локальные требования. В Codex при соседних файлах приоритет у `AGENTS.override.md`. Установленный отдельно `coordinate-work` берёт матрицу, профиль и форму передачи из подключённого каталога. [Codex](https://learn.chatgpt.com/docs/build-skills) · [Gemini CLI](https://geminicli.com/docs/cli/using-agent-skills/) · [Claude Code](https://code.claude.com/docs/en/skills)

## Подключение в обычном ChatGPT

Откройте пустой обычный чат либо добавьте источники в отдельный ChatGPT Project. Для примера «объясни каталог и подготовь передачу аналитической задачи» приложите следующие файлы **из одного ZIP**. Можно объединить их в текстовое вложение, подписав каждый раздел относительным путём. Добавьте локальное правило проекта.

- `AGENTS.md` и `instructions/governance/routing-matrix.md`;
- из `instructions/core/` — `creator-vibe-lens.md`, `model-behavior-baseline.md`, `collaboration-baseline.md` и `quest-governance.md`;
- для передачи — `instructions/profiles/multi-agent-development.md`, `.agents/skills/agent-handoff/SKILL.md` и `.agents/skills/agent-handoff/assets/handoff.md`.

Для режима координатора приложите тот же профиль и форму, `.agents/skills/coordinate-work/SKILL.md`, а для работы с кодом также `instructions/core/testing-baseline.md` и `instructions/governance/review-loops.md`. В обычном ChatGPT достаточно написать **«Включи режим координатора»**. Если вы ещё не выбрали инструмент, координатор спросит о нём. Можно сразу написать «Включи режим координатора. Работаем в отдельных чатах ChatGPT». Координатор учтёт ваш выбор и уточнит, какие чаты задействовать, если вы их ещё не назвали. При переносе поручений и ответов сохраняйте ID поручения и номер попытки вместе с материалами и версией. Для задач QUEST приложите также перечисленные ниже материалы.

Для начала в обычном режиме скопируйте следующий запрос, подставив свою ревизию и правило проекта.

> Используй приложенный каталог Agents.md версии <тег или SHA>. Примени документы по типу задачи, затем локальное правило <правило>. Объясни назначение каталога. Когда я попрошу подготовить поручение, выдай его текст здесь. Если нужен дополнительный источник, укажи его путь и для чего он нужен.

Для инженерной SPEC приложите также `instructions/core/quest-mode.md`, применимые профили, `instructions/governance/spec-linter.md`, соседние `spec-rubric.md` и `review-loops.md` и выбранную по `quest-governance.md` форму из `templates/specs/`. Передайте исходную задачу, материалы проекта и имеющуюся SPEC. Для продолжения EXEC получателю нужен доступ к подтверждению владельца для этой постановки. Сохранение в проекте и результаты тестов отмечайте после выполнения. Если в вашем ChatGPT workspace доступны Skills, можно также загрузить навык вместе с его ресурсами. [Проекты ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) · [Skills в ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## Связанные документы

- [QUEST: выбор формы](../core/quest-governance.md)
- [QUEST: фаза и вложения](../core/quest-mode.md)
- [AGENTS.md](../../AGENTS.md)
- [instructions/core/creator-vibe-lens.md](../core/creator-vibe-lens.md)
- [instructions/onboarding/AGENTS.consumer.template.md](./AGENTS.consumer.template.md)
- [instructions/onboarding/AGENTS.override.template.md](./AGENTS.override.template.md)
- [instructions/governance/document-contract.md](../governance/document-contract.md)
- [instructions/onboarding/local-environment.md](./local-environment.md)
- [templates/codex/local-environment/README.md](../../templates/codex/local-environment/README.md)

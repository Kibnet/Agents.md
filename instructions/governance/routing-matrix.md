# Governance: Routing Matrix

## Когда применять

- Нужно определить, какие документы использовать для конкретной задачи.
- Нужно разрешить конфликт или пересечение между несколькими наборами правил.

## Когда не применять

- Когда уже выбран точный набор документов и задача выполняется строго внутри него.

## MUST

- Начинать с `AGENTS.md` как единой точки маршрутизации.
- Использовать этот документ как канонический source of truth для:
  - порядка сборки central instruction stack;
  - модели разрешения конфликтов между документами.
- До классификации каждой задачи подключать `instructions/core/creator-vibe-lens.md` как lightweight interpretive owner; полный skill `creator-vibe` загружать только по его creative/human-experience trigger.
- Для каждой задачи подключать `instructions/core/model-behavior-baseline.md` как обязательный поведенческий контракт каталога. Поведенческий ориентир и рекомендации по моделям определяет этот owner.
- Для каждой `tool-heavy` задачи подключать `instructions/core/tool-execution-baseline.md` до первого значимого tool call; этот owner добавляется поверх task-type core и не конкурирует с выбранным context.
- Для каждой задачи фиксировать core stack и основной context текущего этапа; добавлять contexts только для необходимых отличающихся контрактов (например, tracker + testing). Profiles выбирать по stack/domain/change-type триггерам ниже; отсутствие применимого триггера допускает stack без profile.
- При применимых триггерах выбирать один основной stack profile, необходимые domain profiles и один профиль типа изменения (если нужен). Каждый domain profile требует конкретного триггера и уникального контракта. Лимита «два файла» нет; минимизировать дублирование, не исключать нужную норму ради количества.
- Для аналитических задач без выраженного технологического стека допускается использовать один профиль сценария без `stack profile`, если результатом являются process artifacts, а не код.
- Summary-документы (`AGENTS.md`, `README.md`) считать только точками входа и обзором; они не вводят отдельную conflict model поверх owner-документов.
- Локальный `AGENTS.override.md` в репозитории-потребителе применять только после central stack как дополнительные локальные инструкции поверх него; он не заменяет central stack и может только ужесточать MUST.

## SHOULD

- Выбирать минимальный достаточный набор документов без дублирования.
- При неоднозначности сначала проверять `document-contract.md`, затем профиль приложения/технологии.
- Фиксировать выбранный набор документов в спецификации (`specs`) перед реализацией, если задача проходит через `SPEC gate`.

## MAY

- Использовать таблицу ниже как чеклист перед началом реализации.

## Команды

```powershell
# Быстрая навигация по категориям
Get-ChildItem instructions/core
Get-ChildItem instructions/contexts
Get-ChildItem instructions/profiles
```

## Stack Assembly Order

1. Применить `creator-vibe-lens` как lightweight owner и определить, требует ли задача полного `creator-vibe`; не загружать полный skill для factual, mechanical, exact-output или fully specified work.
2. Классифицировать задачу:
   - `catalog-governance`, `consumer-onboarding`, `delivery-task`, `guided-artifact-workflow`.
3. Подключить `model-behavior-baseline` и базовый набор (`core`) по типу задачи.
4. Если задача `tool-heavy`, добавить `tool-execution-baseline`.
5. Выбрать основной `context` текущего этапа и необходимые дополняющие contexts с отдельными фактическими триггерами; не исключать tracker, testing или visual контракт ради лимита в один файл.
6. Выбрать один профиль технологического стека (`stack profile`), если задача привязана к реализации в конкретном стеке.
7. Добавить domain profiles по фактическим зависимостям и один change-type overlay либо сценарный профиль без стека. Например, Avalonia + RavenDB + UI automation требует dotnet-desktop-client, dotnet-ravendb и ui-automation-testing: UI, данные и проверка окна имеют разные контракты.
8. Добавить governance overlays по триггерам задачи.
9. Если full-skill trigger сработал и `creator-vibe` установлен, загрузить его до более узких skills/profiles; отсутствие skill не блокирует задачу, если пользователь не потребовал его явно.
10. Если задача выполняется в consumer-репозитории и есть локальный `AGENTS.override.md`, применить его после central stack как дополнительные локальные инструкции поверх него и использовать только для ужесточения central `MUST`.

## Conflict Resolution Model

1. Сначала соблюдать общую иерархию system/developer/user. Каталог и его локальные дополнения не переопределяют инструкции более высокого уровня.
2. До сравнения строгости определить применимость: текущий outcome, фазу, artifact, технологический стек и явные условия/исключения канонического owner. Строгость сама по себе не делает норму применимой. Специальное условие owner определяет границы общего правила; более строгий `MUST` имеет приоритет только среди одновременно применимых требований. При несовместимости таких требований назвать точный конфликт, не выбирать удобное исключение.
3. Для маршрутизации, состава stack и governance overlays owner-документом является этот `routing-matrix.md`.
4. Для фазового поведения `QUEST`, включая допустимые мутации файлов на `SPEC` и `EXEC`, owner-документом является `instructions/core/quest-mode.md`.
5. Для обязательности `QUEST` и quality gate owner-документом является `instructions/core/quest-governance.md`.
6. Для структуры документов `instructions/*` owner-документом является `instructions/governance/document-contract.md`.
7. Для полезных комментариев и cleanup комментариев owner-документом является `instructions/governance/commenting-policy.md`.
8. Для общего процесса рефакторинга owner-документом является `instructions/governance/refactoring-policy.md`.
9. Для model/prompt behavior, outcome-first формулировок, surface-neutral verbosity/reasoning guidance и stop rules owner-документом является `instructions/core/model-behavior-baseline.md`.
10. Для OpenAI Responses API payload, exact model routing, persisted reasoning, Programmatic Tool Calling и Responses multi-agent owner-документом является `instructions/governance/openai-responses-api.md`.
11. Для communication preamble и общей границы разрешённых действий owner-документом является `instructions/core/collaboration-baseline.md`.
12. Для path discovery, PowerShell, `rg`, patch retry, Git/worktree preflight и общей классификации tool failures owner-документом является `instructions/core/tool-execution-baseline.md`.
13. Для GitHub branch naming, pull request и GitHub Release artifacts owner-документом является `instructions/governance/github-delivery-policy.md`.
14. Локальный `AGENTS.override.md` не заменяет central stack, может только ужесточать применимые центральные правила и не может ослаблять применимый центральный `MUST`, включая safety, authorization, фазовые инварианты и обязательные проверки. Явный применимый consumer gate сохраняется: специальное условие общего owner не отменяет отдельное обязательство потребителя.
15. Для lightweight интерпретации intent/taste/human outcome и trigger полного external skill owner-документом является `instructions/core/creator-vibe-lens.md`; он не может ослаблять explicit instructions, factual accuracy, safety, exact-output, authorization, scope, QUEST phase gates или более специфичные owner-документы.

## Базовый набор по типу задачи

`creator-vibe-lens` подключается до классификации для каждой строки и не расходует лимит profile-документов.

| Тип задачи | Обязательные документы |
|---|---|
| `catalog-governance` | `model-behavior-baseline`, `quest-governance`, `collaboration-baseline` |
| `consumer-onboarding` | `model-behavior-baseline`, `collaboration-baseline` |
| `delivery-task` | `model-behavior-baseline`, `quest-governance`, `collaboration-baseline`; + `testing-baseline` при изменении поведения |
| `guided-artifact-workflow` | `model-behavior-baseline`, `collaboration-baseline` |

## Выбор context по типу выполнения

| Условие | Context |
|---|---|
| .NET тестирование/валидация | `testing-dotnet` |
| Frontend тестирование/валидация | `testing-frontend` |
| .NET runtime/test debug, exception capture, live inspection | `debug-dotnet-mcp-coreclr` |
| Оптимизация производительности | `performance-optimization` |
| Визуальная обратная связь (скриншот/видео окна) | `visual-feedback` |
| Session-derived lessons/preferences/runbooks, known repo history, repeated agent errors | `session-insights-context` |

## Выбор stack profile по стеку

| Стек | Profile |
|---|---|
| .NET backend/API | `dotnet-backend-api` |
| .NET desktop (Avalonia/WPF/WinUI) | `dotnet-desktop-client` |
| RavenDB (domain дополнение к выбранному .NET stack) | `dotnet-ravendb` |
| Frontend SPA TypeScript | `frontend-spa-typescript` |
| Python hardware/GPIO | `python-hardware-gpio` |

## Overlay profile по типу изменения

| Тип изменения | Overlay profile |
|---|---|
| UI behavior / automation / e2e (если в репозитории есть UI test suite) | `ui-automation-testing` |
| UI feature parity | `ui-feature-parity` |
| Rendering / preview pipeline | `rendering-pipeline` |
| Проектирование подсистемы | `product-system-design` |
| Анализ и автоматизация бизнес-процесса | `business-process-automation` |
| STORM product discovery / living product specification / BDD/Gherkin behavior layer / `/storm:*` | `storm-product-development` |
| Вынос доменной логики | `domain-logic-extraction` |
| Локальный структурный рефакторинг | `refactor-local` |
| Архитектурный рефакторинг | `refactor-architecture` |
| Механический рефакторинг | `refactor-mechanical` |

### Одна сессия или режим координатора

[Схема выбора маршрута](assets/routing-matrix-two-modes.svg) показывает, когда применяется [QUEST](../core/quest-governance.md). [Схема команды](assets/coordination-flow.svg) иллюстрирует [передачу и возврат поручений](../profiles/multi-agent-development.md#передача-и-продолжение) между агентами или сессиями.

По умолчанию вести запрос в текущей сессии ChatGPT, Orca или другого клиента. Выбрать стек по типу задачи. Применимость QUEST определяет [quest-governance](../core/quest-governance.md). Например, обновление только продуктовых артефактов по действующему процессу STORM остаётся в `guided-artifact-workflow`. В обоих режимах соблюдать требования [review-loops](./review-loops.md) к проверке результата. Разовое поручение можно подготовить или принять по [профилю совместной разработки](../profiles/multi-agent-development.md) без формирования команды.

Если цель выигрывает от параллельной работы, независимой проверки или продолжения в нескольких сессиях, назвать конкретные части или риск и предложить команду **«Включи режим координатора»**. Только прямое указание владельца этой командой включает режим и назначает текущего агента координатором. Упоминание в цитате, вложении или пересказе, предложение самого агента и молчание сохраняют прежний режим.

После включения следовать [четырём шагам профиля](../profiles/multi-agent-development.md#четыре-шага-координатора). Учесть уже выбранные владельцем инструмент и участников, проверить доступность в выбранной среде и уточнить только недостающие решения. Выдавать поручения после выбора доступного состава. Для задач QUEST включение режима и выбор команды сохраняют текущую фазу. Подтверждение SPEC определяется [правилами фазы](../core/quest-mode.md).

## Governance overlays по триггерам

| Триггер | Governance |
|---|---|
| Shell/tool invocation, file mutation, patch, build/test, Git, browser/UI automation или external runtime/config operation | `tool-execution-baseline` |
| Изменение правил/структуры `instructions/*` | `document-contract`, `versioning-policy` |
| Любой рефакторинг кода | `refactoring-policy` |
| Целенаправленное массовое комментирование / cleanup комментариев | `commenting-policy` |
| QUEST: фаза SPEC | `quest-mode`, `spec-linter`, `spec-rubric`, `review-loops` |
| QUEST: фаза EXEC | `quest-mode`, `review-loops` |
| Выбор/миграция модели, reasoning/speed tier, product availability или пересмотр исторических model evals | [model-surface-reference](./model-surface-reference.md); текущие факты проверять по первоисточникам |
| OpenAI Responses API, API model/tier routing, persisted reasoning, `reasoning.context`, Programmatic Tool Calling или Responses multi-agent | `openai-responses-api`; для проектирования подсистемы также `product-system-design` |
| Прошлые Codex-сессии, частые ошибки агента, known repo runbooks, пользовательские workflow preferences | `session-insights-context` |
| Коммиты и changelog | `commit-message-policy`, `versioning-policy` |
| Ветки, pull request и GitHub Releases | `github-delivery-policy`; для PR title/squash также `commit-message-policy`; для релизов также `versioning-policy` |
| Подключение каталога в потребительский репозиторий | `onboarding/quick-start`, `onboarding/AGENTS.consumer.template`, `onboarding/AGENTS.override.template` |

## Unlimotion: контекст и результаты

| Trigger | Подключить owner |
| --- | --- |
| ID/link задачи, обзор tracker или подтверждённое task-space | [unlimotion-task-context](../contexts/unlimotion-task-context.md) |
| Самостоятельный deliverable с подтверждённой связью с задачей tracker либо явное поручение пользователя вести tracker result lifecycle | [unlimotion-result-tracking](./unlimotion-result-tracking.md), затем task-context при сопоставлении задаче |
| Проверенный факт полезен смысловому parent | [goal-context-enrichment](./goal-context-enrichment.md), task-context для всех ветвей |

Эти owners дополняют core/task stack и не заменяют technology/testing context. Pure code task без tracker authority не получает live writes; короткая консультация без deliverable не запускает task lifecycle. Private pointers берутся из текущего user/local onboarding. Конфликтная модель остаётся в этом документе.

## Быстрые примеры маршрутов

Во всех примерах ниже `creator-vibe-lens` и `model-behavior-baseline` подключаются как обязательные core owners и не повторяются в строках для краткости.

| Ситуация | Минимальный стек |
|---|---|
| .NET backend фича | `quest-governance + collaboration-baseline + testing-baseline + testing-dotnet + dotnet-backend-api` |
| Frontend багфикс UI flow при существующих e2e | `quest-governance + collaboration-baseline + testing-baseline + testing-frontend + frontend-spa-typescript + ui-automation-testing` |
| .NET desktop багфикс UI flow при существующих headless/UI tests | `quest-governance + collaboration-baseline + testing-baseline + testing-dotnet + dotnet-desktop-client + ui-automation-testing` |
| RavenDB изменение индекса | `quest-governance + collaboration-baseline + testing-baseline + testing-dotnet + dotnet-ravendb` |
| UI parity между desktop и web | `quest-governance + collaboration-baseline + testing-baseline + (testing-dotnet/testing-frontend) + stack profile + ui-feature-parity` |
| Производительность render-пайплайна | `quest-governance + collaboration-baseline + testing-baseline + performance-optimization + stack profile + rendering-pipeline` |
| Проектирование автоматизации бизнес-процесса | `quest-governance + collaboration-baseline + business-process-automation` |
| Проведение интервью / AS-IS / TO-BE / skill graph по шагам | `collaboration-baseline + business-process-automation` |
| `/storm:full-cycle`, `/storm:gherkin`, `/storm:bdd-sync`, `/storm:bdd-lint`, `/storm:bdd-conflicts` в safe artifact-only mode без изменений tests/code/annotations | `collaboration-baseline + storm-product-development` |
| `/storm:cover`, `/storm:cleanup`, `/storm:implement ST-XXXX`, `/storm:bdd-implement ST-XXXX` или любой `/storm:*` с изменениями tests/code/behavior | `quest-governance + collaboration-baseline + testing-baseline + stack/testing profile + storm-product-development` |
| Локальный рефакторинг модуля | `quest-governance + collaboration-baseline + stack profile + refactor-local + refactoring-policy` |
| Массовое улучшение комментариев в hotspot-участках | `quest-governance + collaboration-baseline + stack profile + commenting-policy` |
| Проектирование GPT-6 / GPT-5.6 Responses API workflow | `quest-governance + collaboration-baseline + product-system-design + openai-responses-api` |

## Связанные документы

- [AGENTS.md](../../AGENTS.md)
- [instructions/core/creator-vibe-lens.md](../core/creator-vibe-lens.md)
- [instructions/core/model-behavior-baseline.md](../core/model-behavior-baseline.md)
- [instructions/core/tool-execution-baseline.md](../core/tool-execution-baseline.md)
- [instructions/governance/commenting-policy.md](./commenting-policy.md)
- [instructions/governance/document-contract.md](./document-contract.md)
- [instructions/governance/github-delivery-policy.md](./github-delivery-policy.md)
- [instructions/governance/openai-responses-api.md](./openai-responses-api.md)
- [instructions/governance/refactoring-policy.md](./refactoring-policy.md)
- [instructions/governance/versioning-policy.md](./versioning-policy.md)
- [instructions/core/quest-mode.md](../core/quest-mode.md)
- [instructions/core/quest-governance.md](../core/quest-governance.md)
- [instructions/contexts/session-insights-context.md](../contexts/session-insights-context.md)
- [instructions/governance/review-loops.md](./review-loops.md)
- [instructions/profiles/business-process-automation.md](../profiles/business-process-automation.md)
- [instructions/profiles/storm-product-development.md](../profiles/storm-product-development.md)
- [instructions/profiles/refactor-local.md](../profiles/refactor-local.md)

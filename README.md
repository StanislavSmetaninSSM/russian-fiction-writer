# Как писать художественную прозу на русском

[Russian Fiction Writer](SKILL.md) — папочный скилл для работы над сценой, главой или романом. В [оглавлении](references/skills/notron-chronicle-writer/SKILL.md) девять глав. У каждой свой файл и два самостоятельных примера. [Практикум](references/skills/notron-prose-examples/SKILL.md) связывает отрывки, которые стоит читать подряд.

Все художественные образцы взяты из глав 00–02 «Хроник Нотрона». Для знакомства с методом откройте [главу о диалоге](references/skills/notron-chronicle-writer/references/dialogue.md). Прочитайте [ответы Майрин и Эйралии](references/skills/notron-prose-examples/references/refusal.md), затем [разговор Люциана с Эвиалом и Равносом](references/skills/notron-prose-examples/references/friends.md). При вычитке сравните с ними собственную сцену по [двум отдельным вопросам о ясности и качестве прозы](references/skills/notron-chronicle-writer/references/review-checklist.md).

## Установка

Скопируйте весь каталог нужной редакции в папку скиллов агента под именем `russian-fiction-writer`. Для установки из локальной копии достаточно корневого `SKILL.md` и всего каталога `references/` с сохранением вложенности. Точка входа — [SKILL.md](SKILL.md). Главы лежат в `references/skills/notron-chronicle-writer/references/`, примеры — в `references/skills/notron-prose-examples/references/`. Для чтения интернет не нужен.

При вызове укажите скилл `russian-fiction-writer`, задачу и место в рукописи. Уточните, какой текст нужно сохранить дословно. Для редактуры одного фрагмента полезны конец предыдущей сцены и начало следующей.

## Дополнительные руководства

В комплекте сохранены редакторские инструменты и лицензии пяти дополнительных скиллов. Руководства адаптированы для работы с авторской прозой. Ссылки в правой колонке ведут к исходным редакциям для атрибуции.

| Скилл в комплекте | Автор, исходная редакция и лицензия |
|---|---|
| [novel-writing](references/skills/novel-writing/SKILL.md) | wgwtest · [c57b5c6](https://github.com/wgwtest/novel-writing/tree/c57b5c6b35d30d692a06c7fe9cc030bd4ea7af14/novel-writing) · [MIT](references/skills/novel-writing/LICENSE) |
| [dialogue](references/skills/dialogue/SKILL.md) | J Wynia · [e02ec7e](https://github.com/jwynia/agent-skills/tree/e02ec7e226a6e4f8419fd3b88a1d8e472d421b32/skills/creative/fiction/character/dialogue) · [MIT](references/skills/dialogue/LICENSE) |
| [prose-style](references/skills/prose-style/SKILL.md) | J Wynia · [e02ec7e](https://github.com/jwynia/agent-skills/tree/e02ec7e226a6e4f8419fd3b88a1d8e472d421b32/skills/creative/fiction/craft/prose-style) · [MIT](references/skills/prose-style/LICENSE) |
| [novel-revision](references/skills/novel-revision/SKILL.md) | J Wynia · [e02ec7e](https://github.com/jwynia/agent-skills/tree/e02ec7e226a6e4f8419fd3b88a1d8e472d421b32/skills/creative/fiction/structure/novel-revision) · [MIT](references/skills/novel-revision/LICENSE) |
| [cliche-transcendence](references/skills/cliche-transcendence/SKILL.md) | J Wynia · [e02ec7e](https://github.com/jwynia/agent-skills/tree/e02ec7e226a6e4f8419fd3b88a1d8e472d421b32/skills/creative/fiction/craft/cliche-transcendence) · [MIT](references/skills/cliche-transcendence/LICENSE) |

Дополнительная проверка файлов рукописи из `novel-writing` использует Python 3. Англоязычные анализаторы лексики и ритма используют Deno. Для проверки клише скрипт лежит в `cliche-transcendence/scripts/orthogonality-check.ts`. В исходном руководстве также упоминается необязательная утилита `entropy.ts` из отдельного проекта `story-sense`. В этот набор она не входит.

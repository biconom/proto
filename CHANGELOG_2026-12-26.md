# 2026-12-26 — proto 0.3.44 (ветка `feature/new-tree`)

## Статус дерева

`biconom.types.Tree.status` (поле 11), приходит в `DictionaryService.GetDictionary.trees`.

| Значение | Смысл | Что делать фронту |
|---|---|---|
| `ACTIVE` | работает | показывать |
| `UNAVAILABLE` | пока или временно недоступно | скрыть |
| `ARCHIVED` | закрыто, новых покупок нет | показывать прошлое как архив, без кнопки покупки |
| `CANCELLED` | отменено, не запустится | скрыть |

`License.Plan.enabled` теперь `true`, только если тариф включён **и** дерево `ACTIVE`: кнопку покупки
достаточно привязать к нему. Попытка купить иначе — `FAILED_PRECONDITION LICENSE_PLAN_DISABLED`.

Меняет статус администратор: `admin.MarketingService.SetTreeStatus` (ROOT). Ошибки: `INVALID_ARGUMENT
TREE_STATUS_INVALID`, `NOT_FOUND TREE_NOT_FOUND`.

## Экран расстановки

Признак дерева с очередью — `License.Plan.placement_queue_duration > 0` (секунды ожидания). У остальных
деревьев 0, для них ничего не меняется.

1. `MarketingService.GetPlacementQueue { tree_id }` — весь экран одним ответом:
   - `next_place.chain_ids` — путь «Это вы → 1 линия → 2 линия»: индекс = номер линии, последний — слот,
     под который ставим;
   - `next_place.places` — его первая линия по порядку мест; без `slot_id` — свободно; следующее место —
     `next_place.parent_branch_number`;
   - `items` — кто ждёт (ближайший срок первым, до 100), `auto_placement_at` — когда система поставит сама;
     дальше — `ListPendingManualPlacementSlots { tree_id, cursor }`.
2. Кнопка «Поставить» — `PurchaseManualPlacement { slot_id: { id }, target_location: { parent_id,
   parent_branch_number } }` с местом из `next_place`. Бесплатно.
3. После успеха и при ошибке `SLOT_PLACEMENT_MOVED` запросить экран заново.

| Ошибка | Когда |
|---|---|
| `FAILED_PRECONDITION SLOT_PLACEMENT_MOVED` | показанное место уже занято или прислано другое место |
| `FAILED_PRECONDITION SLOT_LICENSE_NOT_ACTIVE` | у партнёра нет действующего слота в этом дереве |
| `FAILED_PRECONDITION SLOT_ALREADY_PLACED` | слот уже стоит |
| `FAILED_PRECONDITION SLOT_PLACEMENT_DISABLED` | дерево без очереди |
| `FAILED_PRECONDITION SLOT_CAPACITY_UPGRADE_DISABLED` | ширина слота в дереве с очередью не докупается |

`executor_slot_id = 0` — действующего слота нет: очередь видна, `next_place` не заполнено.

## Имена деревьев меняются

Менять будет сама миграция при запуске нового дерева. **Обращайтесь к дереву по `id`: он не меняется.** Имя
(`Tree.name`, `License.Plan.title`) — только для показа.

| `Tree.id` | Имя сейчас | Имя после запуска | `Tree.status` |
|---:|---|---|---|
| 1 | `Lite` | `Lite Archive` | `ARCHIVED` |
| 2 | `Pro` | `Pro Archive` | `ARCHIVED` |
| 3 | `Ultra` | `Ultra` | `CANCELLED` |
| 4 | — | уточняется | `ACTIVE` |

Если иконка, баннер или стиль выбирается по имени дерева, после переименования они пропадут: перевести на `id`.

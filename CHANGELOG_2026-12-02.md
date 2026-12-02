# 2026-12-02 — proto 0.3.42 (core 1.10.70), proto 0.3.43 (core 1.10.71)

## Фильтр истории транзакций

`biconom.client.transaction.HistoryRequest.filter` (новое поле 3, `HistoryFilter`). Без `filter` — поведение прежнее.

| Поле | Смысл |
|---|---|
| `conditions` | Вид операции с аргументами (`Condition.kind` — oneof на все 34 вида карточек). Между собой — ИЛИ. Номер варианта = номер поля `Entry.details`. |
| `partner_username` | Точный логин (без учёта регистра): участник карточки в любой роли — отправитель, получатель, инициатор, приглашённый, источник. |
| `currency_ids` | Валюта проводки, до 32. |
| `created_from` / `created_to` | Окно времени `[from, to)`, секунды. |

Аргументы вида необязательны; заданные сужают вид (между собой И). Например `marketing_voucher_purchase { tree_id: 1 }` — покупки лицензий WinLite, `license_referral_bonus { tree_id: 2, initiator_username: "ivan" }` — бонусы WinPro от ivan, `staking_income { deposit_id: 3425 }` — доход по депозиту.

Ответ — те же блоки-группы целиком (группа попадает, если в ней есть подходящая проводка пользователя). Курсор следующей страницы — `groupId` последнего блока, как раньше.

Ошибка `INVALID_ARGUMENT` / `TRANSACTION_HISTORY_FILTER_INVALID`: условий > 128, условие без вида, числовой аргумент = 0, логин > 64 символов, валют > 32 или валюта 0, `created_from >= created_to`, граница вне 1970..2106. Неизвестный логин — не ошибка, под него ничего не подходит.

Чекбоксы UI («Винлайт», «Винпро», «Переводы входящие»…) собираются на фронте из условий.

---

## Для фронта: как подключить фильтры в истории транзакций

### 1. Что отправлять

Тот же `TransactionService.History`, в запрос добавляется `filter`. Пример: Винлайт + входящие переводы от партнёра `ivan`, 20 блоков:

```json
{
  "sort": { "direction": "BACKWARD", "limit": 20 },
  "filter": {
    "conditions": [
      { "marketingVoucherPurchase": { "treeId": 1 } },
      { "slotCapacityUpgrade": { "treeId": 1 } },
      { "licenseReferralBonus": { "treeId": 1 } },
      { "licenseDirectBonus": { "treeId": 1 } },
      { "activationBonus": { "treeId": 1 } },
      { "transferIn": {} }
    ],
    "partnerUsername": "ivan"
  }
}
```

Правила:
- `conditions` — ИЛИ: блок попадает, если подходит хоть одно условие. Каждое условие — ровно один вид операции.
- Аргументы внутри условия необязательны и сужают его (между собой И). Пустой объект `{}` — все операции этого вида.
- `partnerUsername`, `currencyIds`, `createdFrom` / `createdTo` — И со всем остальным.
- Без `filter` (или с пустым) — обычная история, как раньше.

### 2. Чекбоксы → условия (предлагаемая раскладка)

Набор чекбоксов решает фронт; бэкенд о них не знает. Отмеченные чекбоксы — склеить их условия в один массив `conditions`.

| Чекбокс | Условия |
|---|---|
| Винлайт | `marketingVoucherPurchase`, `slotCapacityUpgrade`, `slotManualPlacement`, `activationBonus`, `licenseReferralBonus`, `licenseDirectBonus` — все с `{ "treeId": 1 }` |
| Винпро | те же шесть с `{ "treeId": 2 }` |
| Переводы входящие | `transferIn: {}` |
| Переводы исходящие | `transferOut: {}` |
| Внешние переводы (блокчейн) | `receive: {}`, `withdrawal: {}`, `withdrawalFee: {}` |
| Обмен | `exchange: {}` |
| Стейкинг | `stakingDepositFund`, `stakingIncome`, `stakingProfitReinvest`, `stakingBodyReturn`, `stakingExtraIncome`, `stakingReferral`, `stakingRankBonus`, `stakingPromoToken` — все `{}` |
| Дивидендный пул | `dividendPoolClaim`, `reinvestDiscount`, `splitMatchingBonus`, `tradeReferralBonus` — все `{}` |
| WinTime | `winTimeReferral`, `wintimeShopPurchase`, `slotQuestReward`, `quickStartTaskReward`, `quickStartCompletionBonus` — все `{}` |
| Арена и лотерея | `arenaPrize`, `lotteryTicket`, `lotteryPrize` — все `{}` |
| Подарки и корректировки | `gift: {}`, `adjustment: {}` |

`treeId` — тот же номер дерева, что в планах лицензий (`plan.treeId`: 1 — Win Lite, 2 — Win Pro).

### 3. Партнёр (partnerLogin)

- Поле ввода → `filter.partnerUsername`. Точный логин, регистр не важен, пробелы по краям обрезаются. Поиска по началу нет.
- Находит операции, где партнёр — отправитель или получатель перевода, инициатор бонуса (лицензии, покупка токена, матчинг), приглашённый (WinTime) или источник реферальной стейкинга.
- Несуществующий логин — не ошибка, просто пустой список: показать «ничего не найдено».
- Пустое поле — не отправлять (или отправить пустую строку — сервер считает её «не задано»).

### 4. Период и валюта (необязательно)

- `createdFrom` / `createdTo` — ISO-время, окно `[from, to)`: `"createdFrom": "2026-12-01T00:00:00Z", "createdTo": "2026-12-02T00:00:00Z"` — ровно 1 декабря по UTC.
- `currencyIds: [3]` — только операции в WINZU (id валют — из справочника валют).

### 5. Пагинация

Как раньше: `cursor` следующей страницы = `groupId` последнего блока ответа. При подгрузке отправлять **тот же** `filter`. Сменили фильтр — начать с первой страницы (без `cursor`). Пришло меньше `limit` блоков — конец списка.

### 6. Что приходит в ответе

Те же блоки (`Transaction.Group`), что без фильтра, и целиком: если в группе подошла одна операция, придут все её строки (например, входящий перевод и покупка лицензии на эти деньги — одним блоком). Отрисовка не меняется.

### 7. Ошибки

Неверный фильтр — `INVALID_ARGUMENT` (gRPC-web: HTTP 400), текст `TRANSACTION_HISTORY_FILTER_INVALID`. Причины: больше 128 условий; условие без вида (`{}` вместо `{ "transferIn": {} }`); числовой аргумент `0`; логин длиннее 64; больше 32 валют или валюта `0`; `createdFrom >= createdTo`. Показывать «некорректный фильтр»; при правильной сборке из таблицы выше не возникает.

## Суточный лимит исходящих USDT (proto 0.3.43, core 1.10.71)

Новый бит маркетинговых флагов `daily_outgoing_limit` (поле 8 в
`biconom.admin.marketing.GetMarketingFlagsResponse` и `SetMarketingFlagsRequest`,
только ROOT). По умолчанию выключен.

Включён — за скользящие 24 часа сумма исходящих USDT счёта плюс новая операция
не может превысить 1000 USDT (константа в core). В сумму входят:

| Операция | Что считается |
|---|---|
| Перевод (`WalletCurrencyService.Transfer`) | сумма перевода другому аккаунту; комиссия и переводы между своими кошельками — нет |
| Вывод (`WalletCurrencyService.WithdrawalCreate`) | сумма вывода в обработке или выполненного; комиссия, отменённые и отклонённые — нет |

Другие валюты лимитом не ограничены и в сумму не входят.

Превышение — `FAILED_PRECONDITION` с кодом `DAILY_OUTGOING_LIMIT_EXCEEDED`:
- `Transfer` — перевод не выполняется;
- `WithdrawalCreate` — подтверждение не создаётся;
- подтверждение вывода (`ConfirmationService`, кнопка «Подтвердить») — вывод не
  создаётся, подтверждение остаётся неподтверждённым. Лимит мог исчерпаться
  после создания заявки — фронт показывает текст ошибки, а не «успешно».

Остаток лимита в ответе не передаётся.


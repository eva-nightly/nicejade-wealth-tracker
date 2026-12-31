# Unique selling propositions

_Each USP is sourced to a business document (verbatim) and mapped to the components that deliver it._

## Personal wealth overview

Record balances across accounts and currencies, and view net worth, asset allocation, and changes together; updates leave a snapshot.

- **Sources:**
  - `repository/README.md`: "它延续了您在生财有迹里已经熟悉的方式：记下账户余额，看见净值与配置如何变化，写下理财过程中的见解，并为重要的财务目标留下进度。在此之上，GainMore 把资产与周期性支出放进同一个私密工作区，依照确定的规则指出下一步值得做的事，并在您主动询问时，依据您自己的记录给出 AI 洞察。"
- **Not in the sources:** The quotes do not mention recording balances across currencies or that updates leave a snapshot.
- **Delivered by:**
  - `client/src/helper/report::netWorthAsOf`, matched on name "net" in netWorthAsOf; name "worth" in netWorthAsOf; description "record" in its description

## Recurring expenses and financial goals in one workspace

Track recurring expenses, upcoming renewals, and goal progress against recorded balances alongside assets.

- **Sources:**
  - `repository/README.md`: "它延续了您在生财有迹里已经熟悉的方式：记下账户余额，看见净值与配置如何变化，写下理财过程中的见解，并为重要的财务目标留下进度。在此之上，GainMore 把资产与周期性支出放进同一个私密工作区，依照确定的规则指出下一步值得做的事，并在您主动询问时，依据您自己的记录给出 AI 洞察。"
- **Not in the sources:** The quotes do not mention upcoming renewals or say that goal progress is tracked against recorded balances.
- **Delivered by:** _no linked components_

## A prioritized next step

The product presents one priority action at a time and states its basis; users decide whether to complete, defer, or ignore it.

- **Sources:**
  - `repository/README.md`: "它延续了您在生财有迹里已经熟悉的方式：记下账户余额，看见净值与配置如何变化，写下理财过程中的见解，并为重要的财务目标留下进度。在此之上，GainMore 把资产与周期性支出放进同一个私密工作区，依照确定的规则指出下一步值得做的事，并在您主动询问时，依据您自己的记录给出 AI 洞察。"
- **Not in the sources:** The quotes do not say there is one action at a time, that its basis is stated, or that users can complete, defer, or ignore it.
- **Delivered by:** _no linked components_

## On-demand AI explanations

When users ask, AI uses their records to organize facts and identify assumptions and uncertainty, rather than deciding for them.

- **Sources:**
  - `repository/README.md`: "它延续了您在生财有迹里已经熟悉的方式：记下账户余额，看见净值与配置如何变化，写下理财过程中的见解，并为重要的财务目标留下进度。在此之上，GainMore 把资产与周期性支出放进同一个私密工作区，依照确定的规则指出下一步值得做的事，并在您主动询问时，依据您自己的记录给出 AI 洞察。"
- **Not in the sources:** The quotes do not say AI organizes facts, identifies assumptions and uncertainty, or refrains from deciding for users.
- **Delivered by:**
  - `client/src/helper/aiContext::buildSystemContext.prompt`, matched on named by the model while reading the business documents

## Free tier without a payment method

Users can create a personal wealth space on the free tier without providing a payment method.

- **Sources:**
  - `repository/README.md`: "免费版无需绑定付款方式，即可建立个人财富空间，并包含一定额度的资产记录、周期性支出、财务目标与每月 AI 积分。希望容纳更多记录、保留更长历史，或使用更深的 AI 规划时，可以按需升级。各档包含的内容以 [定价页](https://gainmore.ai/zh/pricing) 为准。"
- **Delivered by:** _no linked components_

## Wealth Tracker data migration

Accounts, history, insights, goals, and custom currencies can be converted to a GainMore backup and imported.

- **Sources:**
  - `repository/README.md`: "账户、历史记录、见解、目标与自定义货币，都可以转成 GainMore 的备份再导入。见解会作为笔记迁入。若负债仍以正数保存，转换时会改为负数，以便在净值中正确扣减。"
- **Delivered by:**
  - `scripts/convert-wealth-tracker-gainmore::scripts/convert-wealth-tracker-gainmore.mjs`, matched on name "wealth" in scripts/convert-wealth-tracker-gainmore.mjs; name "convert" in scripts/convert-wealth-tracker-gainmore.mjs; name "track" in scripts/convert-wealth-tracker-gainmore.mjs; +7 more
  - `scripts/convert-wealth-tracker-gainmore::cleanGoal`, matched on name "goal" in cleanGoal; path "wealth" in scripts/convert-wealth-tracker-gainmore; path "convert" in scripts/convert-wealth-tracker-gainmore; +7 more
  - `server/src/controllers/backup::importData`, matched on name "import" in importData; name "data" in importData; path "backup" in server/src/controllers/backup

## Coverage

- **Statements linked to code:** 4 of 11 · rule: 1/5 · usp: 3/6
- **Artifacts reached from the business:** 5 of 310 linkable artifacts in the scan
- **How the links were made:** candidates from names, paths, routes and endpoints in your own code, confirmed by the model.

### Reach by area

- Helper: 2 of 124
- Controllers: 1 of 46
- Desktop: 0 of 40
- Models: 0 of 26
- Other: 0 of 25
- Scripts: 2 of 16
- .github: 0 of 13
- .routify: 0 of 6
- Lang: 0 of 2
- Routes: 0 of 2
- Advice: 0 of 1
- Assets: 0 of 1
- Backup: 0 of 1
- Custom Currency: 0 of 1
- Goals: 0 of 1
- Insights: 0 of 1
- Middleware: 0 of 1
- Password: 0 of 1
- Records: 0 of 1
- User Settings: 0 of 1

### Linked to nothing (7)

- **usp** Recurring expenses and financial goals in one workspace: The only words that matched a name, path or route are too short to mean one thing (goal), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** A prioritized next step: The only words that matched a name, path or route are too short to mean one thing (user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **usp** Free tier without a payment method: The only words that matched a name, path or route are too short to mean one thing (user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The product does not connect to banks, serve ads, trade, cancel subscriptions, or transfer funds for the user.: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** Users maintain their own records, and data can be exported at any time.: The only words that matched a name, path or route are too short to mean one thing (data, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** The free tier currently allows up to 20 asset accounts and 1 active goal.: The only words that matched a name, path or route are too short to mean one thing (goal), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** An import exceeding the current plan's limits is rejected with a notice; the user can retry the same file after upgrading.: The only words that matched a name, path or route are too short to mean one thing (file, same, user), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.

## Gaps

- ⚠️ Rule "AI runs only after the user clicks; it cannot modify user da…" was dropped: no grounded source.

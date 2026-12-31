# Business rules

_Each rule is sourced verbatim, marked verifiable (yes/no), and linked to the components it governs._

### Rule 1

The product does not connect to banks, serve ads, trade, cancel subscriptions, or transfer funds for the user.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "GainMore 不连接银行，不投放广告，也不会替您交易、取消订阅或转移资金。记录由您维护，数据可以随时导出。建议始终只是建议。更完整的介绍见 [GainMore 官网](https://gainmore.ai/)（[中文页面](https://gainmore.ai/zh)）。"
- **Components:** _no linked components_

### Rule 2

Users maintain their own records, and data can be exported at any time.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "GainMore 不连接银行，不投放广告，也不会替您交易、取消订阅或转移资金。记录由您维护，数据可以随时导出。建议始终只是建议。更完整的介绍见 [GainMore 官网](https://gainmore.ai/)（[中文页面](https://gainmore.ai/zh)）。"
- **Components:** _no linked components_

### Rule 3

The free tier currently allows up to 20 asset accounts and 1 active goal.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "免费版目前可容纳 20 个资产账户和 1 个进行中的目标。若备份超出当前套餐额度，导入会被拒绝并给出提示；升级后用同一份文件再次导入即可。"
- **Components:** _no linked components_

### Rule 4

An import merges with existing data rather than deleting it; matching fields in accounts of the same type are overwritten.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "登录 [GainMore](https://app.gainmore.ai/)，打开「设置 → 数据」，选择生成的 JSON 导入。导入前会显示即将写入的数量，请先核对再确认。导入会并入现有数据，不会删去已有内容；同类型账户里相同的字段会被覆盖。"
- **Components:**
  - `server/src/controllers/backup::importData`, matched on name "import" in importData; name "data" in importData

### Rule 5

An import exceeding the current plan's limits is rejected with a notice; the user can retry the same file after upgrading.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "免费版目前可容纳 20 个资产账户和 1 个进行中的目标。若备份超出当前套餐额度，导入会被拒绝并给出提示；升级后用同一份文件再次导入即可。"
- **Components:** _no linked components_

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

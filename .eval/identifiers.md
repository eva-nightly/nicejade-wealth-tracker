# Identifiers in this code

Every row is a `@uxid` comment in this repository, written above a declaration (`// @uxid <id>`) or above a declaration (`{# @uxid <id> #}`). Search the code for an
id to find its place, wherever the file has moved. Ids are permanent: never edit or remove one, and copy
none: a new component gets its own on Eva's next scan.

## Components (1)

| identifier | file | description |
| --- | --- | --- |
| `client/index.html::ClientPage` | client/index.html | Web page at /client, titled "生财有迹 - 个人资产跟踪与分析工具". 生财有迹（Wealth Tracker）是一款专注于个人资产跟踪与分析的应用；其核心功能是：全面记录并展示用户的资产状况，帮助用户清晰地了解财务现状；结合每种资产的特性和当前经济环境，利用 AI 技术进行分析，并提供适宜的财务建议。 0 interactive elements. |

## The code on the way to the AI: endpoint handlers and functions that call a model (1)

| identifier | file | description |
| --- | --- | --- |
| `server/src/controllers/advice::callOpenAI` | server/src/controllers/advice.ts | Function 'callOpenAI'. Params: openai, messages, model, temperature. |

## Instructions sent to a model (3)

| identifier | file | description |
| --- | --- | --- |
| `client/src/helper/aiContext::buildSystemContext.prompt` | client/src/helper/aiContext.ts | Prompt returned by 'buildSystemContext' (704 chars). |
| `client/src/helper/constant::PROMPT_TEMPLATE` | client/src/helper/constant.ts | Prompt / instruction constant 'PROMPT_TEMPLATE' (1798 chars). |
| `client/src/helper/constant::REPORT_PROMPT_TEMPLATE` | client/src/helper/constant.ts | Prompt / instruction constant 'REPORT_PROMPT_TEMPLATE' (1400 chars). |

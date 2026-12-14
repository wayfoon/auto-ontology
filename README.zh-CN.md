# Auto Ontology

**语言**：简体中文 ｜ [English](./README.md)

![BEAVER 榜第 1](https://img.shields.io/badge/BEAVER_leaderboard-%231-76b900)

![BIRD-Interact 榜第 1](https://img.shields.io/badge/BIRD--Interact_leaderboard-%231-76b900)

> NVIDIA Auto Ontology 是一个开源库，能从现有的库表结构、元数据与查询历史中**自动起草本体（ontology）**，经专家认证后，通过 MCP / CLI / REST API 把可信的业务语义层提供给任意 Agent，让 text-to-SQL 更准、工具调用与 token 更少。当前版本 `1.4.0`，许可证 `Apache-2.0`，要求 Python `>=3.12,<3.14`。

Agent 已经能检索文档、查询数据库，但**可靠性才是智能分析的门槛**：一个回答得更快却算错了的营收数字，价值为零。Agent 需要上下文才能答准——每个业务概念是什么意思、数据落在哪里、彼此怎么关联、指标怎么算、从哪里来、能不能信。**本体就是承载这些上下文的那张「受治理的地图」**：把人问的概念映射到背后的数据。

Auto Ontology 从已有上下文起草本体初稿、跨系统对齐定义，并通过 MCP、CLI、API 对外提供服务。它不替代你已有的语义模型，而是与之互补；借助 [Apache Ossie](https://ossie.apache.org/) 保持模型可移植。结构化数据分析（text-to-SQL）是第一个落地场景，后续会扩展到非结构化数据与更多有依据的智能分析。

**「Auto」只覆盖初稿这一步。** 专家编辑与认证依然不可替代——尤其是 schema 和元数据表达不出来的业务逻辑（例如财务上收入如何确认、哪些客户算活跃）。Auto Ontology 的作用是压缩机械劳动，把专家时间留给需要判断的地方。

衡量本体价值的标准只有一个：**同一个 Agent，带上本体比不带本体，答案准确率提升多少、工具调用与 token 减少多少**。这需要评测，而好的评测需要领域专家给出用户真实会问的问题、并经业务专家核对答案。在公开基准上，Auto Ontology 在 [BIRD-Interact](https://bird-interact.github.io/) 与 [BEAVER](https://beaverbench.github.io/#leaderboard) 上排名第一——两者分别测试交互流程中带歧义输入的 text-to-SQL，以及大型脏库上的 text-to-SQL 准确率。

---

## 1. 它能做什么

| 能力               | 说明                                                           |
| ---------------- | ------------------------------------------------------------ |
| **发现（Discover）** | 从元数据生成企业本体；接入已有本体与语义模型；构建 AI 可用的知识图谱                         |
| **落地（Ground）**   | 为 Agent 提供指标、实体、关系的可信业务含义；对齐系统间互相冲突的定义                       |
| **验证（Validate）** | 专家认证前先用真实问题测试初稿；用目录与检索到的定义校验生成的 SQL、数据行与答案；每个答案都返回 SQL 和执行步骤 |
| **暴露（Expose）**   | 通过 MCP、CLI、API 把语义上下文提供给任意 Agent 框架                          |
| **进化（Learn）**    | 把认证过的修正与使用记录回流到本体，让共享上下文随使用持续改进                              |

**什么时候最需要本体：**

- 问题多样、开放、有歧义
- 数据散落在多个来源，定义重叠甚至冲突
- 语义必须跨运行、跨团队、跨 Agent 复用并受治理
- 模型或上下文预算装不下全部文档
- 用户用业务术语提问，需要路由到正确的数据源与粒度

**什么时候不必上：** 只有一个建模良好的数据源、且问题集合固定时，直接写 SQL 往往就够。

---

## 2. 核心概念：本体回答六个问题

| 问题      | 本体元素              | 在 Auto Ontology 中的实现                                 |
| ------- | ----------------- | ---------------------------------------------------- |
| 它是什么意思？ | 概念（Concept）       | 术语（Term），如「客户」「发票行」，带描述与同义词                          |
| 它在哪里？   | 映射（Mapping）       | 列属性（Column Attribute）把术语绑定到存放它的表与列                   |
| 它和谁关联？  | 关系（Relationship）  | 表间 JOIN，含桥接表：声明的主外键，加上经数据验证的推断关联                     |
| 怎么计算？   | 指标（Metric）        | SQL 属性（SQL Attribute）：挂在术语下、经复核的 SQL（如毛利），复用后各答案算法一致 |
| 从哪里来？   | 血缘（Lineage）       | 每个术语与属性链接到来源表、列；每个答案都返回其 SQL                         |
| 该不该用？   | 认证（Certification） | 专家认证名称、描述与属性；已认证元素在 UI 与检索结果中标记为「已复核」                |

本体以语义图形式在 UI 中可视化。一次对 Wide World Importers 示例库的编译生成了 **31 个术语**；选中「Order」可查看其描述、关联术语、映射列与 SQL 属性（见原项目 `docs/assets/ontology-graph.png`）。

---

## 3. 工作原理

整体分两阶段：**生成一份由人认证的本体** → **Agent 基于它回答问题**。

### 3.1 生成本体

**目录采集（Catalog ingest）**：读取表、列、键、视图与查询历史；开启 PII 检测时打标签；把表和列嵌入 pgvector。

**语义编译（Semantic compilation）** 分两遍：

| 阶段  | 关键动作                                                                                                                                    | 实现手段                                                                          |
| --- | --------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 单表遍 | 用 SQL 采样值、统计不同值与日期格式；模型识别外键候选与桥接表、写列描述、命名术语与同义词                                                                                         | SQL + 规则 + `REASONING` + `EMBED`，每次处理 3 张表，并发上限 `SEMANTIC_LLM_MAX_INFLIGHT=6` |
| 跨表遍 | 把仅靠名称前缀区分的同构表归为术语族；把外键列链接到所引用的术语属性（声明键优先，否则向量检索 + 模型挑选，再用两列不同值与 JOIN 结果验证）；为未匹配外键挂载归属；从查询历史抽取 SQL 属性；为桥接表生成 SQL 属性并用 `RERANK` 归属；写列属性描述 | 规则 + `EMBED` + `REASONING` + `RERANK` + SQL                                   |

**输出与认证**：本体落在 Postgres（术语、列属性、SQL 属性、语义外键），向量存 pgvector；可在 UI 或 REST API 中精修并认证；可以 **Ossie YAML** 导入导出（`Settings → Import / Export`，或 `POST /api/model/import`、`POST /api/model/export`）。

关键行为（容易踩坑，务必知道）：

- 目录采集在启动时、每 24 小时、以及新增连接时运行；语义编译默认关闭，需管理员在 **Settings → Management** 打开，之后启动时、每 24 小时及按需运行。
- **每次编译只处理还没有术语的表**，你手工改过的术语会被保留；但**每次编译都会重选每个 JOIN 使用的语义外键**，手动关掉某个关联不会持久生效。
- 模型无法命名术语时，会存一个 `fallback` 占位术语并记日志；该表随后会被跳过，需手工编辑占位术语或重置语义层重新生成。
- 认证只改变「已复核」标记，**不改变 Agent 的检索行为**。
- 编辑保存时会重新生成向量，下一问即刻生效。

### 3.2 回答问题（ReAct 循环）

回答 Agent 是一个 ReAct 循环：`REASONING` 模型一开始**看不到任何 schema**，自己决定下一步调哪个工具。Chat 会先用 `NON_REASONING` 模型把追问改写成独立问题，循环结束后由 `format_and_respond` 组装答案并画图。

| 工具         | 作用                                                                                                                                  | 类型                                      |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| `retrieve` | 按语义（pgvector）与名称（子串）检索语义层：术语、列属性、定义（SQL 属性）、分析；返回描述、样例值、定义 SQL、JOIN 路径（`find_join_path`）与近似副本表。`purpose=information` 用于纯问答（不生成 SQL） | `EMBED` + SQL，不调 LLM                    |
| `run_sql`  | 执行前把表列名与目录及 `retrieve` 结果核对：未知名给出最接近的真实名，未出现在检索结果中的表直接拒绝；执行后最多返回 100 行                                                              | SQL，不调模型                                |
| `submit`   | 同样的校验后执行最终查询；信息类问题留空 `sql`，直接文字作答                                                                                                   | SQL，不调模型                                |
| `grep`     | 结果过长时检索 `run_sql` 的全部行                                                                                                              | 确定性，默认关闭（`TEXT_TO_SQL_REACT_GREP=true`） |
| `ask_user` | 向用户追问并取回答复；永不作答；最后一轮或查询次数用尽时不提供                                                                                                     | 默认关闭，需调用方实现回调                           |
| `predict`  | 对 `retrieve` 命中的表建 KumoRFM 图，用 `NON_REASONING` 写 PQL 并预测，然后结束回合                                                                     | 仅开启 `kumo_prediction_enabled` 时提供       |

**停止条件**：`submit` 干净执行 → 答案 + SQL + 数据行（Chat 中还有图表）；信息类问题 → 纯文字答案；`predict` 执行 → 预测结果；耗尽工具预算 / 连续两次无工具调用 / 模型端点持续失败 → 明确拒答。ReAct Agent **不会主动追问澄清**——「先判断能不能答」由外层 Agent 通过 MCP 的 `check_answerable` 完成。

**关键限额**（可用环境变量调整）：

| 变量                                          | 默认   | 含义                  |
| ------------------------------------------- | ---- | ------------------- |
| `TEXT_TO_SQL_REACT_MAX_TOOL_CALLS`          | 24   | 每问工具调用次数            |
| `TEXT_TO_SQL_REACT_MAX_SQL_RUNS`            | 10   | 每问 `run_sql` 次数     |
| `TEXT_TO_SQL_REACT_MODEL_RETRIES`           | 6    | 每次模型调用重试数           |
| `TEXT_TO_SQL_REACT_MAX_OBSERVATION_CHARS`   | 8000 | 单个工具结果字符数           |
| `TEXT_TO_SQL_REACT_MAX_RESULT_ROWS`         | 100  | `run_sql` 展示行数      |
| `TEXT_TO_SQL_REACT_MAX_TABLES_PER_RETRIEVE` | 6    | 单次 `retrieve` 引入的表数 |
| `TEXT_TO_SQL_REACT_MAX_COLUMNS_PER_TABLE`   | 25   | 宽表展示列数              |

重复的工具调用不会真的再执行一次，而是把模型指回先前结果，但仍计入预算。

### 3.3 可回答性检查

`POST /api/question-entity-coverage`（MCP 暴露为 `check_answerable`）**不写 SQL** 就能评估本体对某问题的覆盖度：

1. `REASONING` 抽取问题中提到的实体；
2. `EMBED` + `REASONING` 在 pgvector 中检索候选列属性、SQL 属性、自定义分析与主题术语，并筛出相关项；
3. 规则计算覆盖率＝有候选（在距离阈值内）或精确匹配到某列样例值的实体占比（PII 列排除）。

Chat 不调用它；外层 Agent 应先调它，再决定是否需要向用户澄清。

---

## 4. 系统架构

```mermaid
flowchart LR
  subgraph clients["客户端"]
    direction TB
    ui["浏览器：Web UI"]
    rest["脚本：REST API + API Token"]
    mcpc["MCP 客户端：Cursor、Claude Desktop、Agent"]
  end
  mcp["MCP Server：只读工具（FastMCP，3003）"]
  fe["Web 应用 / 认证 / API 网关（Next.js，3000）"]
  subgraph private["内网"]
    direction TB
    be["后端：text-to-SQL Agent、目录与本体 API（FastAPI，3001）"]
    ing["采集与语义编译（FastAPI，3002）"]
    pg[("Postgres + pgvector：应用数据、目录、本体、向量")]
  end
  src[("源数据库：13 个连接器")]
  models["模型端点：NVIDIA NIM 或 OpenAI 兼容（推理/非推理/嵌入/重排）"]
  vault["Vault（可选）：连接凭据"]
  kumo["KumoRFM（可选）：预测"]
  ui --> fe
  rest --> fe
  mcpc --> mcp
  mcp -- "公共 API" --> fe
  fe --> be
  fe -- "用户、会话、设置" --> pg
  be -- "触发采集与编译" --> ing
  be --> pg
  ing --> pg
  be -- "执行 SQL" --> src
  ing -- "读取 schema 与样例值" --> src
  be --> models
  ing --> models
  be -.-> vault
  ing -.-> vault
  be -.-> kumo
```

| 组件                  | 技术栈                             | 职责                                        | 端口   |
| ------------------- | ------------------------------- | ----------------------------------------- | ---- |
| 前端                  | Next.js、Better Auth、Prisma      | Chat / 目录 / 分析的 Web UI；认证与 RBAC；公共 API 网关 | 3000 |
| 后端                  | FastAPI（Python 3.12+）、LangChain | text-to-SQL Agent、目录与本体 API               | 3001 |
| 采集服务                | FastAPI（Python 3.12+）           | 目录采集与语义编译                                 | 3002 |
| MCP Server          | FastMCP                         | 基于公共 API 的只读 Agent 工具                     | 3003 |
| Postgres + pgvector | PostgreSQL 17                   | 目录、本体、应用数据、向量库                            | 5432 |
| HashiCorp Vault     | 可选                              | 连接凭据存储                                    | —    |

> **安全边界（架构硬约束）**：浏览器和 REST 客户端走 3000，MCP 客户端走 3003（它调用同一套公共 API）。**3001 与 3002 必须留在内网**：后端信任前端通过 `x-auto-ontology-user-id` 请求头转发的用户身份，采集服务的接口（ingest / delete / reset / compile）自身没有任何认证。MCP Server 不在 Docker Compose 或 Helm chart 中，需单独部署在实例旁边。

---

## 5. 快速开始（Docker Compose）

用 Docker Compose 跑通 Wide World Importers（微软官方示例销售库）。前置条件：带 Compose v2 的 Docker、[uv](https://docs.astral.sh/uv/)、以及 [build.nvidia.com](https://build.nvidia.com) 申请的 NVIDIA API Key（`nvapi-...`）。

**1）克隆仓库并创建 `.env`：**

```bash
git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology
cp .env.example .env
```

在 `.env` 中设置：

```dotenv
DEFAULT_MODELS_API_KEY=nvapi-...
AUTH_SECRET=<长随机串，例如 openssl rand -base64 32 的输出>
APP_URL=http://localhost:3000
POSTGRES_PASSWORD=<新密码>
CONNECTION_STRINGS=postgresql://postgres:<同上密码>@postgres:5432/wideworldimporters
AUTO_ONTOLOGY_ADMIN_PASSWORD=<新密码>
PGADMIN_PASSWORD=<新密码>
```

Compose 会把所有服务暴露到宿主机：Web（3000）、后端（3001）、采集服务（3002）、pgAdmin（5050）和 Postgres。**只在可信机器上运行，并替换所有默认密码。** `.env.example` 还按模型角色分别设了 API Key：把每个 `nvapi-your-api-key-here` 换成你的 Key，或删掉这些行让它们回落到 `DEFAULT_MODELS_API_KEY`。

**2）启动 Postgres 并装载示例库**（seed 脚本在 auto-ontology-eval 仓库）：

```bash
docker compose up -d --wait postgres
git clone https://github.com/NVIDIA/auto-ontology-eval.git ../auto-ontology-eval
(cd ../auto-ontology-eval && uv sync && cp .env.example .env && \
  POSTGRES_PASSWORD='<同上密码>' \
  uv run python scripts/seed/seed_wwi.py --database-name wideworldimporters --drop)
```

**3）构建并启动其余服务：**

```bash
docker compose up -d --build
```

**4）打开 <http://localhost:3000>**，用 `.env` 里的 `AUTO_ONTOLOGY_ADMIN_EMAIL` 与 `AUTO_ONTOLOGY_ADMIN_PASSWORD` 登录。进入 **Settings → Semantic Compilation** 打开语义编译。采集在启动时执行，编译随即开始，完成时显示 **Semantic compilation is ready**。

**5）在 Chat 里提问：**

> 2015 年 6 月，宾夕法尼亚州售卖「USB food flash drive - sushi roll」的营收是多少？

Agent 会把「营收」「产品」「州」解析为本体的术语，顺着关系找到所需的 JOIN 并执行查询。答案连同 SQL 与步骤一起返回，便于对照源数据核查：

```text
答案：2015 年 6 月宾夕法尼亚州该商品营收为 588.80 美元，来自 3 条发票行。

SQL：  SELECT SUM(il.extendedprice) AS revenue, COUNT(*) AS invoice_lines
       FROM sales.invoicelines il
       JOIN sales.invoices i             ON il.invoiceid = i.invoiceid
       JOIN warehouse.stockitems si      ON il.stockitemid = si.stockitemid
       JOIN sales.customers c            ON i.customerid = c.customerid
       JOIN application.cities ct        ON c.deliverycityid = ct.cityid
       JOIN application.stateprovinces sp ON ct.stateprovinceid = sp.stateprovinceid
       WHERE si.stockitemname = 'USB food flash drive - sushi roll'
         AND sp.stateprovincename = 'Pennsylvania'
         AND i.invoicedate >= '2015-06-01' AND i.invoicedate < '2015-07-01'

步骤：解析术语：发票行（营收）、库存商品、州、发票
       JOIN 路径：发票行 → 发票 → 客户 → 城市 → 州
       按数据校验过滤值后执行
```

**6）问一个数据回答不了的问题**（示例库没有广告数据）。通过 MCP 接入的 Agent 会先检查可回答性，再请你澄清：

```text
你：   2015 年 6 月 sushi roll 这款 U 盘的广告支出回报率是多少？
Agent：check_answerable → 覆盖率 0.5；没有任何术语覆盖「广告支出」
Agent：我能查到这款商品当月的营收，但这份数据没有广告支出，
       无法计算回报率。你要的是 2015 年 6 月的营收吗？或者广告支出
       记录在另一个我该接入的数据源里？
```

**排错提示**：重启后 UI 左侧导航不显示，通常是浏览器持有过期会话 Cookie——清除 `localhost:3000` 的站点数据后重新登录。其余安装问题见 [setup skill 的排错指南](./skills/nvidia-ontology-setup/references/troubleshooting.md)。

---

## 6. 接入你的 Agent


### 6.1 MCP Server（推荐）

[MCP](https://modelcontextprotocol.io) Server 通过 ontology 向任意 MCP 客户端提供**只读**工具。每个用户通过 Auto Ontology 登录，每次调用都按其权限执行。

| 用途   | 工具                                                                                                          |
| ---- | ----------------------------------------------------------------------------------------------------------- |
| 就绪检查 | `check_readiness`：这个部署能不能答题                                                                                 |
| 术语检索 | `search_terms`、`get_term`、`get_term_columns`、`get_term_sql_attributes`、`get_sql_attribute`、`describe_table` |
| 可回答性 | `check_answerable`：本体是否覆盖该问题                                                                                |
| 提问   | `ask_question`：返回答案、SQL 与数据行                                                                                |

启动（指向你的部署）：

```bash
AUTO_ONTOLOGY_API_URL=http://localhost:3000 \
  uvx --from "git+https://github.com/NVIDIA/auto-ontology.git#subdirectory=mcp" auto-ontology-mcp
```

Cursor（`~/.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "auto-ontology": { "url": "http://localhost:3003/mcp" }
  }
}
```

Claude Desktop（`claude_desktop_config.json`），用 [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) 桥接：

```json
{
  "mcpServers": {
    "auto-ontology": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:3003/mcp"]
    }
  }
}
```

改完配置后重启客户端，弹出提示时登录。登录、配置与排错见 [docs/mcp.md](./docs/mcp.md)。

### 6.2 Agent Skills

仓库自带三个技能，教编码 Agent 使用 Auto Ontology（入口见 [AGENTS.md](./AGENTS.md)）：

| 技能                                                                   | 覆盖范围             |
| -------------------------------------------------------------------- | ---------------- |
| [`nvidia-ontology-setup`](./skills/nvidia-ontology-setup/)           | 安装、连接数据源、编译、验证就绪 |
| [`nvidia-ontology-management`](./skills/nvidia-ontology-management/) | 检查、建模、认证、导入导出与发布 |
| [`nvidia-ontology-query`](./skills/nvidia-ontology-query/)           | 提问并校验 SQL、数据行与答案 |

### 6.3 REST API

对 Web 应用地址调用 `POST /api/chat/completions` 提问。API Token 在用户菜单 → **API Tokens** 中创建。响应是 SSE 流：`result` 事件携带答案，`data: [DONE]` 表示结束。

```bash
curl -N http://localhost:3000/api/chat/completions \
  -H "x-api-key: $AUTO_ONTOLOGY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question": "How many orders shipped last week?"}'
```

```python
import json
import os

import requests

response = requests.post(
    "http://localhost:3000/api/chat/completions",
    headers={"x-api-key": os.environ["AUTO_ONTOLOGY_API_TOKEN"]},
    json={"question": "How many orders shipped last week?"},
    stream=True,
    timeout=900,
)
response.raise_for_status()

for line in response.iter_lines(decode_unicode=True):
    if not line or not line.startswith("data:"):
        continue
    payload = line.removeprefix("data:").strip()
    if payload == "[DONE]":
        break
    event = json.loads(payload)
    if event["type"] == "result":
        print(event["answer"]["response"])
        print(event["answer"]["sql_code"])
    elif event["type"] == "error":
        raise RuntimeError(event["message"])
```

事件类型、多轮会话与网关信任边界见 [docs/conversation-api.md](./docs/conversation-api.md)；其余操作见 [OpenAPI 规格](./docs/openapi/auto-ontology-api.json)。

**Ossie 互操作**：兼容 [Apache Ossie](https://ossie.apache.org/) 语义模型交换标准，通过 Ossie converter 导入导出模型定义。导入遇到 HTTP 409（`detail.code: model_import_conflict`）时，按 `detail.conflicts` 处理 ID 冲突：导出目标目录、用其已有 ID 替换传入文档中的对应 ID 及其全部引用；同名目录对象**绝不隐式合并**。若给出 `identity_path_mismatch`，先检查已有对象的导出路径，再修正传入对象的父路径与引用，或给真正的新对象分配不同 ID 与路径；需要修目录时以 `detail.resolution` 为准。写入前的目录与语义身份冲突校验失败、以及导入过程中的完整性冲突，都会回滚整个事务。

---

## 7. 数据源、模型与预测

### 7.1 连接器（13 个）

PostgreSQL、MySQL、Oracle、Databricks、Snowflake、ClickHouse、Trino、Google BigQuery、Apache Kyuubi、HeavyDB、Microsoft Fabric（Warehouse / Lakehouse SQL endpoint，需可选安装）、DuckDB、SQLite。

在 **Settings → Connections** 添加连接，或写入 `CONNECTION_STRINGS`。URL 写法、范围限定与凭据存储见 [docs/connections.md](./docs/connections.md)。

> 注：官方 README 正文写「12 engines」、架构图写「11 connectors」，与源码 `auto_ontology/connectors/` 实际清单不符；本中文版按源码清单统一为 **13 个**。

### 7.2 模型角色（4 类）

使用 `nvapi-` Key 时，各角色默认指向 [build.nvidia.com](https://build.nvidia.com) 上的 NVIDIA NIM：

| 角色              | 默认模型                                    | 用途                                          |
| --------------- | --------------------------------------- | ------------------------------------------- |
| `REASONING`     | `nvidia/nemotron-3.5-lightning-30b-a3b` | 驱动回答 Agent 与 `check_answerable`，构建本体，检测 PII |
| `NON_REASONING` | `nvidia/nemotron-3.5-lightning-30b-a3b` | 追问改写、图表规划、预测 PQL 编写、交互分析中的快速步骤              |
| `EMBED`         | `nvidia/nemotron-3.5-embed-1b`          | 把表、列、术语、SQL 属性嵌入 pgvector，并匹配问题             |
| `RERANK`        | `nvidia/nemotron-3.5-rerank-8b`         | 编译时为桥接表 SQL 属性选定归属术语；**答题时不用**              |

要用自托管 NIM 或任意 OpenAI 兼容端点，设置 `<ROLE>_ENDPOINT`、`<ROLE>_API_KEY`、`<ROLE>_MODEL`。未设置的字段回落到 `DEFAULT_MODELS_<FIELD>`，因此最简做法是填好 `DEFAULT_MODELS_*` 再按需覆盖；`*_API_KEY` 还会回落到旧变量 `NVIDIA_API_KEY`。**模型须支持结构化输出；采集与查询必须用同一个嵌入模型。** 全部变量见 [`.env.example`](./.env.example)。

### 7.3 预测（可选，默认关闭）

设置 `KUMO_RFM_API_URL`（端点需要时再设 `KUMO_RFM_API_KEY`）指向 KumoRFM，并用 `kumo_prediction_enabled` 功能开关打开预测：设 `KUMO_PREDICTION_ENABLED=true`，或在 `configurations` 表中写一行（表配置优先）。**只配 URL 不会启用预测。** KumoRFM 在你指定的端点、Auto Ontology 之外运行：Agent 把检索命中的表的数据行发给它，最多 `KUMO_MAX_TABLES` 张（默认 20）。超出表数、内存或时间预算的预测会被拒绝而不是截断。启用前请审核发送内容，并完成组织内部的数据评审。

---

## 8. 评估

[auto-ontology-eval](https://github.com/NVIDIA/auto-ontology-eval) 用同一模型在 [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) 上，以固定问题集对比「带本体 / 不带本体」的准确率并打分。可用公开基准（如 BIRD），也可用[你自己的问题与标准 SQL](https://github.com/NVIDIA/auto-ontology-eval#evaluate-your-own-data)。

---

## 9. 源码结构导览

| 路径                                            | 作用                                                  |
| --------------------------------------------- | --------------------------------------------------- |
| `auto_ontology/connectors/`                   | 13 个数据库连接器、连接串工厂、Vault 凭据                           |
| `auto_ontology/ingestion_service/`            | 目录采集、语义编译调度                                         |
| `auto_ontology/semantic/`                     | 术语抽取、语义外键、SQL 属性、桥接表、嵌入等编译步骤                        |
| `auto_ontology/catalog/`、`auto_ontology/dal/` | 目录模型与数据访问层                                          |
| `auto_ontology/retrieval/`                    | text-to-SQL ReAct Agent、`retrieve`、`run_sql`、可回答性检查 |
| `auto_ontology/conversations/`                | 多轮会话、SSE 事件                                         |
| `auto_ontology/vdb/`、`auto_ontology/utils/`   | pgvector 向量库与嵌入等工具                                  |
| `auto_ontology/pii_detection/`                | PII 检测                                              |
| `frontend/`                                   | Next.js 前端、Better Auth、Prisma schema                |
| `mcp/`                                        | FastMCP Server（独立子项目，独立 venv 与 CI）                  |
| `skills/`                                     | 三个 Agent 技能                                         |
| `alembic/`                                    | 数据库迁移                                               |
| `helm/`、`docker-compose.yml`、`Dockerfile`     | 部署产物                                                |
| `docs/`                                       | 架构、连接、认证、对话 API、MCP 文档与 OpenAPI 规格                  |

---

## 10. 部署到 Kubernetes

发布产物在 NGC：`nvcr.io/nvidia/auto-ontology`（后端 + 采集）、`nvcr.io/nvidia/auto-ontology-frontend`、`nvcr.io/nvidia/auto-ontology-mcp`，Helm chart 在 `https://helm.ngc.nvidia.com/nvidia`。步骤：

```bash
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update
# 在文件里写密钥，勿放命令行；chmod 600 且不要提交到 git
# auto-ontology-secrets.yaml: defaultModelsApiKey / postgresPassword /
# adminEmail / adminPassword / connectionStrings(可选)
helm install auto-ontology nvidia/auto-ontology -f auto-ontology-secrets.yaml
kubectl port-forward svc/frontend 3000:3000
```

`adminEmail` 与 `adminPassword` 必填（自助注册已禁用，用于创建首个管理员）。若用户从非 `http://localhost:3000` 的地址访问，须把 `appUrl` 设为完全相同的前端 Origin。详见 [DEPLOYMENT.md](./DEPLOYMENT.md)。

---

## 11. 参考文档

| 主题                 | 文档                                                                           |
| ------------------ | ---------------------------------------------------------------------------- |
| Helm 部署            | [DEPLOYMENT.md](./DEPLOYMENT.md)                                             |
| 架构与流水线             | [docs/architecture.md](./docs/architecture.md)                               |
| 连接、范围与 Vault       | [docs/connections.md](./docs/connections.md)                                 |
| 认证、SSO 与 API Token | [docs/authentication.md](./docs/authentication.md)                           |
| 对话 API             | [docs/conversation-api.md](./docs/conversation-api.md)                       |
| MCP Server         | [docs/mcp.md](./docs/mcp.md)                                                 |
| REST API           | [docs/openapi/auto-ontology-api.json](./docs/openapi/auto-ontology-api.json) |

---

## 12. 贡献

欢迎提交 Bug 修复、连接器、文档与示例，请先阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。要集成 Agent 平台、应用或存储服务，请[提交集成申请](https://github.com/NVIDIA/auto-ontology/issues/new?template=integration.yml)。

---

## 13. 许可证与声明

Auto Ontology 采用 [Apache License 2.0](./LICENSE)，SPDX 标识 `Apache-2.0`。每个 NVIDIA 编写的源文件都带有 SPDX 头。第三方开源组件及其许可证、项目地址见 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)，容器镜像新增组件见 [`CONTAINER_THIRD_PARTY_NOTICES.md`](./CONTAINER_THIRD_PARTY_NOTICES.md)。

**注意与免责声明**：本软件会在运行时自动检索、访问外部材料；这些材料不随软件分发，仅受各自独立的条款、条件与许可证约束。你须自行查找、审阅并遵守全部适用条款，并验证所检索材料的安全性、完整性与适用性。软件按「现状」提供，不作任何明示或默示保证；作者不对材料的检索结果、以及你使用或无法使用本软件或相关材料所导致的任何损失、损害、责任或法律后果承担责任。

运行时交互的外部材料包括：

- 你配置的模型端点，默认为 NVIDIA API 目录（`integrate.api.nvidia.com`、`ai.api.nvidia.com`），受各提供方与模型的条款约束；
- KumoRFM 服务，仅在设置 `KUMO_RFM_API_URL` 时使用，受 Kumo 的条款约束；
- 你的源数据库，受你与这些系统相关的协议约束。

安全漏洞请按 [SECURITY.md](./SECURITY.md) 所述方式报告。

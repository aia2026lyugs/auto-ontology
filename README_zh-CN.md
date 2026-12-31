<!--
SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES.
All rights reserved.
SPDX-License-Identifier: Apache-2.0
-->

# Auto Ontology

[![#1 on the BEAVER leaderboard](https://img.shields.io/badge/BEAVER_leaderboard-%231-76b900)](https://beaverbench.github.io/#leaderboard)
[![#2 on the BIRD-Interact leaderboard](https://img.shields.io/badge/BIRD--Interact_leaderboard-%232-76b900)](https://bird-interact.github.io/)

*阅读英文版本：[English](README.md)*

## 简介

智能体可以检索文档和查询数据库，但可靠性仍是智能体分析的关键门槛：即使更快地得到收入指标，如果数值不正确，也毫无价值。智能体需要上下文才能准确回答：每个业务概念是什么意思、存在哪里、彼此如何关联、应如何计算、数据来自何处，以及是否可信。本体论承载这些上下文：它是一张由业务概念映射到底层数据、可共享且受治理的图谱。

NVIDIA Auto Ontology 是一个开放库，可从现有上下文（模式、元数据、查询历史）起草本体论、协调不同系统中的定义，并通过 MCP、CLI 和 API 将其提供给任意智能体运行框架。它可补充你已有的语义模型，而 [Apache Ossie](https://ossie.apache.org/) 则保证模型的可移植性。结构化数据分析（文本转 SQL）是首个应用场景；该库还将扩展到非结构化数据及更多基于可靠依据的智能体分析类型。

名称中的 *Auto* 指的是自动生成第一版草稿。专家编辑和认证仍不可或缺，尤其是模式和元数据中未体现的业务逻辑，例如财务如何确认收入，或哪些客户算作活跃客户。Auto Ontology 减少了所需工作量，让专家把时间用在真正需要判断的事项上。

评估本体论时，应衡量它相较于同一个未使用本体论的智能体能为回答带来多少提升：准确率更高，同时工具调用和 token 更少。要衡量这种提升，需要评测；好的评测需要领域专业知识：使用用户真正会问的问题，并由熟悉业务的人验证答案。在公开基准测试中，Auto Ontology 在 [BIRD-Interact](https://bird-interact.github.io/) 中排名第 2，在 [BEAVER](https://beaverbench.github.io/#leaderboard) 中排名第 1。这些基准测试会在包含歧义用户输入和大型、复杂数据库的交互流程中测试文本转 SQL 的准确率。

Auto Ontology 提供四类工具：

- **构建：**从模式、键、查询历史和采样值起草本体论；专家负责测试、完善和认证。参见[工作原理](#工作原理)。
- **回答：**通过 MCP、REST API 或智能体技能向任意智能体提供上下文；每个回答都返回 SQL 和执行步骤。参见[在智能体中使用](#在智能体中使用)。
- **评估：**在公开基准或自定义问题上，衡量使用本体论与不使用本体论时同一个模型的准确率提升。参见[评估](#评估)和 [auto-ontology-eval 仓库](https://github.com/NVIDIA/auto-ontology-eval)。
- **交换：**使用 [Auto Ontology 转换器](https://github.com/apache/ossie-converters/tree/main/nvidia)以 Apache Ossie YAML 格式导入和导出定义。参见[互操作性](#互操作性)。

以下情况尤其适合使用本体论：

- 问题多样、开放且存在歧义
- 数据分布在许多不同来源中，定义彼此重叠或冲突
- 不同运行、团队和智能体之间需要复用并治理概念含义
- 模型或其上下文窗口无法容纳完整文档
- 用户使用业务术语提问，需要将问题路由到正确的数据源和粒度

如果只有一个建模良好的数据源，且问题集合固定，直接使用 SQL 可能就足够了。

## 工作原理

Auto Ontology 分两个阶段运行：先生成由人员认证的本体论，再由智能体基于本体论回答问题。

本体论通过各自对应的元素回答六个问题：

| 问题 | 元素 | Auto Ontology 中的含义 |
| ------------------------ | ------------- | ---------------------------------------------------------------------------------------------------------------- |
| 它是什么意思？ | 概念 | 一个术语，例如 *Customer* 或 *Invoice Line*，包含描述和同义词 |
| 它在哪里？ | 映射 | 列属性将每个术语关联到存储它的表和列 |
| 它们如何关联？ | 关系 | 表之间的连接，包括桥接表：声明的键，以及经数据验证的推断关系 |
| 如何计算？ | 指标 | SQL 属性：与术语关联并经过审核的 SQL，例如利润率；回答复用这些定义，以一致方式计算每项指标 |
| 数据来自何处？ | 血缘 | 每个术语和属性都关联到其来源表和列；每个回答都会返回 SQL |
| 是否应该使用？ | 认证 | 专家认证名称、描述和属性；已认证元素会标记为经过审核 |

**构建：**摄取服务从源数据库生成第一版草稿，再由人员完善。你可以在**设置 → 配置**中启用语义编译。

- **目录摄取：**读取表、列、键、视图和查询历史；启用 PII 检测时标记 PII；使用 pgvector 为表和列生成嵌入。
- **逐表处理：**使用 SQL 对值进行画像。模型会查找外键候选和连接表、生成列描述并命名术语。
- **跨表处理：**将模式副本归入术语族，并把外键关联到其引用的术语；只有经数据验证的推断关联才会保留。模型会为尚未关联的外键列附加术语，根据查询历史和桥接表建议 SQL 属性，并描述每个列属性。
- **输出：**本体论存储在 Postgres 中，嵌入存储在 pgvector 中；你可以将其导入或导出为 Ossie YAML。
- **认证：**在 Chat 中使用真实问题测试草稿，或通过 MCP 调用 `ask_question`。在 UI 或 API 中完善术语、描述和 SQL 属性，并在确认无误后认证。编辑内容会重新生成嵌入并持久化保存。

<p align="center">
<img src="./docs/assets/build-lifecycle.png" alt="构建流程：输入进入生成工具，专家在认证循环中测试和编辑，并提供反馈" width="800">
</p>

[生成工具流程图](./docs/architecture.md#generate-an-ontology)展示哪些步骤会调用模型，哪些步骤使用 SQL 或规则。

生成结果是可以在 UI 中探索的图谱。以下示例左侧显示 people 表及其连接，右侧显示对应的语义对象及其关系：

<p align="center">
<img src="./docs/assets/ontology-graph.jpg" alt="左侧为 Wide World Importers 的表和连接图，右侧为匹配的本体论术语及其关系" width="800">
</p>

**回答：**推理模型会循环处理每个问题，每次选择一个工具：

- **`retrieve`：**按业务含义和名称搜索本体论中的概念、列含义和命名计算。结果以表和列的形式返回，并包含描述和存储值、带 SQL 的定义以及连接路径。缺少信息时，模型会继续搜索。
- **`run_sql`：**查看已存储的值或测试草拟的查询。执行查询前，系统会根据目录检查表名和列名，并确认表是否出现在 `retrieve` 返回的结果中。
- **`submit`：**提交最终查询和解释。查询会经过检查并执行；若出现错误，错误信息会返回给模型以便修正。对于关于数据本身的问题，例如有哪些表或某术语是什么意思，`retrieve` 会使用 `purpose=information` 查找答案，`submit` 则以文字形式返回结果，无需 SQL。
- **结果：**回答会附带 SQL 和执行步骤，并在 Chat 中显示图表。

<p align="center">
<img src="./docs/assets/answer-evaluation-loop.png" alt="回答流程：问答智能体针对本体论、数据库和 Kumo 使用 retrieve、run SQL、predict 与 submit 工具，并包含认证和反馈循环" width="800">
</p>

如果模型在没有得到可接受查询的情况下达到工具调用次数上限，智能体会说明无法根据当前数据回答该问题。[回答工具流程图](./docs/architecture.md#answer-a-question)展示了整个循环、所用工具及其限制。

在 Chat 中，你可以根据自己的数据检查本体论：每个回答都会显示 SQL，你可以查看数据行、下载 CSV，或查看图表：

<p align="center">
<img src="./docs/assets/qa-example.png" alt="Chat 回答哪些产品带来最高收入和最多客户，并展示生成的 SQL 与收入图表" width="550">
</p>

架构：

```mermaid
flowchart LR
  subgraph clients["客户端"]
    direction TB
    ui["浏览器：Web UI"]
    rest["脚本：带 API token 的 REST API"]
    mcpc["MCP 客户端：Cursor、Claude Desktop、智能体"]
  end
  mcp["MCP 服务器：只读工具（FastMCP，端口 3003）"]
  fe["Web 应用、认证、API 网关（Next.js，端口 3000）"]
  subgraph private["私有网络"]
    direction TB
    be["后端：文本转 SQL 智能体、目录和本体论 API（FastAPI，端口 3001）"]
    ing["摄取和语义编译（FastAPI，端口 3002）"]
    pg[("Postgres + pgvector：应用数据、目录、本体论和嵌入")]
  end
  src[("源数据库：13 种连接器")]
  models["模型端点：NVIDIA NIM 或兼容 OpenAI 的端点（推理、非推理、嵌入、重排）"]
  vault["Vault（可选）：连接凭据"]
  kumo["KumoRFM（可选）：预测"]
  ui --> fe
  rest --> fe
  mcpc --> mcp
  mcp -- "公开 API" --> fe
  fe --> be
  fe -- "用户、会话、设置" --> pg
  be -- "触发摄取和编译" --> ing
  be --> pg
  ing --> pg
  be -- "运行 SQL" --> src
  ing -- "读取模式、采样值" --> src
  be --> models
  ing --> models
  be -.-> vault
  ing -.-> vault
  be -.-> kumo
```

| 组件 | 技术 | 职责 | 端口 |
| ------------------- | --------------------------------- | ------------------------------------------------------------------------------------ | ---- |
| 前端 | Next.js、Better Auth、Prisma | Chat、目录、分析和设置的 Web UI；认证与 RBAC；公开 API 网关 | 3000 |
| 后端 | FastAPI（Python 3.12+）、LangChain | 文本转 SQL 智能体、目录和本体论 API | 3001 |
| 摄取服务 | FastAPI（Python 3.12+） | 数据摄取和语义编译 | 3002 |
| MCP 服务器 | FastMCP | 通过公开 API 提供只读智能体工具 | 3003 |
| Postgres + pgvector | PostgreSQL 17 | 目录、本体论、应用数据和向量存储 | 5432 |
| HashiCorp Vault | 可选 | 存储连接凭据 | 不适用 |

浏览器和 API 客户端通过端口 3000 的 Web 应用访问系统；MCP 客户端通过端口 3003 的 MCP 服务器访问，后者会调用相同的公开 API。即便如此，仍应将端口 3001 和 3002 保留在私有网络中：除了健康检查探测外，这两个服务对所有非 Web 应用来源的请求都会返回 401。所有服务都必须使用相同的 `AUTH_SECRET` 启动；后端和摄取服务在没有该值时会拒绝启动。

完整的流水线说明，以及本体论生成和问题回答的工具流程图，参见：[docs/architecture.md](./docs/architecture.md)。

## 评估

[auto-ontology-eval](https://github.com/NVIDIA/auto-ontology-eval) 用于衡量准确率提升：它在 [NeMo Gym](https://github.com/NVIDIA-NeMo/Gym) 上使用同一模型，在有无本体论的情况下回答一组固定问题，并对两种结果评分，如上方“回答”流程图所示。你可以使用 BIRD 等公开基准进行评估，也可以使用[自己的问题和标准 SQL 答案](https://github.com/NVIDIA/auto-ontology-eval#evaluate-your-own-data)。

## 在智能体中使用

### MCP 服务器

[MCP](https://modelcontextprotocol.io) 服务器通过本体论向任意 MCP 客户端提供只读工具。每位用户都通过 Auto Ontology 登录，每次调用都会遵循该用户的权限。

| 用途 | 工具 |
| ------------- | ------------------------------------------------------------- |
| 就绪状态 | `check_readiness`：此部署当前是否能够回答问题 |
| 术语 | `search_terms`、`get_term`、`get_term_columns`、`get_term_sql_attributes`、`get_sql_attribute`、`describe_table` |
| 问题 | `ask_question`：返回答案、SQL 和数据行 |

针对你的部署运行服务器：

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

Claude Desktop（`claude_desktop_config.json`），通过
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote) 桥接：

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

编辑配置后重启客户端，并在提示时登录。登录、配置和故障排查说明见 [docs/mcp.md](./docs/mcp.md)。

### 智能体技能

有三种技能可以指导编程智能体使用 Auto Ontology。请从 [AGENTS.md](./AGENTS.md) 开始。

| 技能 | 内容 |
| -------------------------------------------------------------------- | ---------------------------------------------------- |
| [`nvidia-ontology-setup`](./skills/nvidia-ontology-setup/) | 安装、连接数据源、编译并验证就绪状态 |
| [`nvidia-ontology-management`](./skills/nvidia-ontology-management/) | 检查、建模、认证、导入/导出和发布 |
| [`nvidia-ontology-query`](./skills/nvidia-ontology-query/) | 提问并验证 SQL、数据行和回答 |

### REST API

在 Web 应用的源站上使用 `POST /api/chat/completions` 提问。在用户菜单 → **API Tokens** 中创建 API token。响应是服务器发送事件流：`result` 事件携带回答，`data: [DONE]` 表示流结束。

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

事件类型、多轮对话和网关信任边界见 [docs/conversation-api.md](./docs/conversation-api.md)。其他所有操作都列在 [OpenAPI 规范](./docs/openapi/auto-ontology-api.json)中。

## 互操作性

Auto Ontology 兼容 [Apache Ossie](https://ossie.apache.org/)，这是用于交换语义模型的开放标准。Ossie 包含一个 [Auto Ontology 转换器](https://github.com/apache/ossie-converters/tree/main/nvidia)，Auto Ontology 使用它以 Ossie YAML 格式导入和导出模型定义。请使用**设置 → 导入/导出**，或调用 `POST /api/model/import` 和 `POST /api/model/export`。

如果导入报告冲突（HTTP 409），响应中会列出每项冲突及解决方法。完整流程见 [`nvidia-ontology-management`](./skills/nvidia-ontology-management/) 技能。

## 连接器与模型

### 数据源

Auto Ontology 支持以下数据源：

- PostgreSQL
- MySQL
- Oracle
- Databricks
- Snowflake
- ClickHouse
- Trino
- Google BigQuery
- Amazon Athena
- Apache Kyuubi
- HeavyDB
- Microsoft Fabric（Warehouse 或 Lakehouse SQL endpoint；可选安装）
- DuckDB
- SQLite

请在**设置 → 连接**中添加连接，或在 `CONNECTION_STRINGS` 中列出。URL 格式、作用域和凭据存储方式见 [docs/connections.md](./docs/connections.md)。

### 文档与对话

管理员可以在**设置 → 文件管理**中上传文件，或使用 `POST /api/documents` 上传。Auto Ontology 接受 docx、pptx、pdf、html、txt、md 和 json 文件。以 JSON 保存的聊天记录会被识别为对话；其他文件则被识别为文档。可以通过 `GET /api/documents/search` 搜索文档，每条结果都会指出页码、幻灯片、章节或 JSON 路径。目前 Chat 智能体尚不会根据文档作答。

上传聊天导出文件前请先检查内容，因为文档会共享给其他用户：

- **拒绝处理：**ChatGPT、Claude 或 ShareGPT 导出文件、以 JSON 保存的 Gemini API 对话，或消息结构不完整的记录。
- **作为共享文档处理：**其他格式的聊天记录、以纯文本保存的聊天记录，或没有已知角色名称的记录。已知角色名包括 user、human、customer、assistant、ai、bot、model 和 agent。

各类数据源的使用权限：

| 数据源 | 使用者 |
| ---------------------------------- | -------------------------------------------------------------------------------------------------- |
| 数据（已连接的数据库） | 所有使用 Chat 的人。使用 Databricks 按用户登录时，每位用户只能看到其账户获准访问的内容 |
| Slack 频道 | 使用应用且属于相应频道的成员 |
| 对话（上传内容和应用内聊天） | 仅上传记录的人，或进行该次聊天的人 |
| 文档 | 管理员可通过搜索访问；计划在 Chat 支持根据文档回答问题后向所有用户开放 |

文档会共享给所有用户，并非只对上传者可见；系统也不会检查其中是否包含个人数据。只上传所有用户都有权读取的内容。

对话记忆默认关闭。在**设置 → 配置**中启用**对话记忆**，让 Chat 使用上传的聊天记录；启用**从应用内聊天学习**以加入应用内聊天；启用**从 Slack 频道学习**以加入 [Slack](./docs/slack/README.md)。文件处理方式见[已上传文件](./docs/architecture.md#uploaded-files)。

### 模型

Auto Ontology 使用五种模型角色。使用 `nvapi-` 密钥时，每种角色默认使用 [build.nvidia.com](https://build.nvidia.com) 上的 NVIDIA NIM：

| 角色 | 默认模型 | 用途 |
| --------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `REASONING` | `nvidia/nemotron-3.5-lightning-30b-a3b` | 运行回答智能体、构建本体论并检测 PII |
| `NON_REASONING` | `nvidia/nemotron-3.5-lightning-30b-a3b` | 改写追问、规划图表、为预测编写 PQL，并执行交互式分析中的快速步骤 |
| `EMBED` | `nvidia/nemotron-3.5-embed-1b` | 在 pgvector 中索引表、列、术语和 SQL 属性，并将问题与它们匹配 |
| `RERANK` | `nvidia/nemotron-3.5-rerank-8b` | 编译期间确定每个桥接表 SQL 属性所属的术语；不用于回答问题 |
| `PARSE` | `nvidia/nemotron-3.5-parse` | 读取上传 PDF 的页面，以及 docx 和 pptx 文件中的图片 |

若要使用自托管 NIM 或任何兼容 OpenAI 的端点，请设置 `<ROLE>_ENDPOINT`、`<ROLE>_API_KEY` 和 `<ROLE>_MODEL`。未设置的字段会回退到 `DEFAULT_MODELS_<FIELD>`，因此最简单的配置方式是填入 `DEFAULT_MODELS_*`，只覆盖不同的项；`*_API_KEY` 也会回退到旧版 `NVIDIA_API_KEY`。`PARSE` 只共享密钥；参见[页面读取器](./docs/architecture.md#page-reader)。请使用支持结构化输出的模型，并确保摄取和查询使用相同的嵌入模型。[`.env.example`](./.env.example) 列出了所有变量。

使用 [OpenRouter](https://openrouter.ai) 密钥（`sk-or-v1-...`）时，各角色默认改用 OpenRouter：`REASONING` 使用 `anthropic/claude-opus-5.6`，`NON_REASONING` 使用 `anthropic/claude-sonnet-5.6`，嵌入和重排仍使用相同的 Nemotron 模型。`PARSE` 没有 OpenRouter 默认值；要读取 PDF 文件，请为它单独设置密钥和端点。

### 预测

设置 `KUMO_RFM_API_URL`（如果端点需要，也要设置 `KUMO_RFM_API_KEY`）以将智能体连接到 KumoRFM，然后通过 `kumo_prediction_enabled` 功能标志启用预测。该标志默认关闭；可设置 `KUMO_PREDICTION_ENABLED=true`，或设置 `configurations` 表中的对应记录，后者优先级更高。仅设置 URL 不会启用预测。

KumoRFM 在你配置的端点运行，位于 Auto Ontology 之外。为回答问题，智能体会向其发送搜索结果涉及的表中的数据行，最多 `KUMO_MAX_TABLES` 张表（默认 20 张）。如果预测超出表数量、内存或时间预算，系统会拒绝请求，而不是截断数据。启用前请审查将要发送的内容，并完成组织的数据审查流程。

## 快速开始

以下步骤通过 Docker Compose 运行 Auto Ontology，并连接 Wide World Importers（Microsoft 的示例销售数据库）。你需要安装 Docker Compose v2 的 Docker、[uv](https://docs.astral.sh/uv/) 和来自 [build.nvidia.com](https://build.nvidia.com) 的 NVIDIA API 密钥（`nvapi-...`）。

1. 克隆仓库并创建 `.env` 文件：

   ```bash
   git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology
   cp .env.example .env
   ```

   然后在 `.env` 中设置以下值：

   ```dotenv
   DEFAULT_MODELS_API_KEY=nvapi-...
   AUTH_SECRET=<a long random string, e.g. from openssl rand -base64 32>
   APP_URL=http://localhost:3000
   POSTGRES_PASSWORD=<a new password>
   CONNECTION_STRINGS=postgresql://postgres:<the same password>@postgres:5432/wideworldimporters
   AUTO_ONTOLOGY_ADMIN_PASSWORD=<a new password>
   PGADMIN_PASSWORD=<a new password>
   ```

   `.env.example` 不包含任何密码或 `AUTH_SECRET`，因此启动前必须设置上述所有值。Compose 会将 Web 应用（3000）发布到所有网络接口；后端（3001）、摄取服务（3002）、pgAdmin（5050）和 Postgres 则绑定到 `127.0.0.1`。在 Linux 上请使用 Docker Engine 28.0 或更高版本：较旧版本可能允许同一网络段中的其他机器访问这些端口。

   `.env.example` 还为各模型角色设置了独立 API 密钥：将每个 `nvapi-your-api-key-here` 替换为你的密钥，或删除这些行以回退到 `DEFAULT_MODELS_API_KEY`。

2. 启动 Postgres 并加载示例数据库。种子脚本位于 auto-ontology-eval 仓库中；请传入你设置的 Postgres 密码：

   ```bash
   docker compose up -d --wait postgres
   git clone https://github.com/NVIDIA/auto-ontology-eval.git ../auto-ontology-eval
   (cd ../auto-ontology-eval && uv sync && cp .env.example .env && \
     POSTGRES_PASSWORD='<the same password>' \
     uv run python scripts/seed/seed_wwi.py --database-name wideworldimporters --drop)
   ```

3. 构建并启动其余服务：

   ```bash
   docker compose up -d --build
   ```

4. 打开 <http://localhost:3000>，使用 `.env` 中的 `AUTO_ONTOLOGY_ADMIN_EMAIL` 和 `AUTO_ONTOLOGY_ADMIN_PASSWORD` 登录。进入**设置 → 配置 → 语义编译**并启用它。摄取会在启动时运行；编译会立即开始，完成后会显示 **Semantic compilation is ready**。

5. 在 **Chat** 中提问：

   > 2015 年 6 月，宾夕法尼亚州的寿司卷 USB 食品闪存盘产品收入是多少？

   智能体会将*收入*、*产品*和*州*解析为本体论中的术语，沿着它们的关系找到所需连接，然后运行查询。回答会附带 SQL 和执行步骤，你可以据此对照源数据检查结果：

   ```text
   Answer:  Revenue for USB food flash drive - sushi roll in Pennsylvania in
            June 2015 was $588.80, from 3 invoice lines.

   SQL:     SELECT SUM(il.extendedprice) AS revenue, COUNT(*) AS invoice_lines
            FROM sales.invoicelines il
            JOIN sales.invoices i             ON il.invoiceid = i.invoiceid
            JOIN warehouse.stockitems si      ON il.stockitemid = si.stockitemid
            JOIN sales.customers c            ON i.customerid = c.customerid
            JOIN application.cities ct        ON c.deliverycityid = ct.cityid
            JOIN application.stateprovinces sp ON ct.stateprovinceid = sp.stateprovinceid
            WHERE si.stockitemname = 'USB food flash drive - sushi roll'
              AND sp.stateprovincename = 'Pennsylvania'
              AND i.invoicedate >= '2015-06-01' AND i.invoicedate < '2015-07-01'

   Steps:   Resolved terms: Invoice Line (revenue), Stock Item, State Province, Invoice
            Joined: invoice line -> invoice -> customer -> city -> state province
            Validated the filter values against the data, then executed
   ```

6. 再询问一个数据无法回答的问题。Wide World Importers 不包含广告数据，因此无法基于该数据计算广告支出。通过 [MCP](#mcp-服务器)连接的智能体会先查找问题中的术语，并请你澄清：

   ```text
   You:    What was return on ad spend for the sushi roll flash drive in June 2015?
   Agent:  search_terms "ad spend" -> no term covers it
   Agent:  I can find revenue for that product, but this data has no
           advertising spend, so I can't compute return on ad spend. Do you
           want June 2015 revenue instead, or is ad spend tracked in another
           source I should connect?
   ```

如果重启后 UI 加载时左侧导航消失，说明浏览器仍持有过期的会话 cookie。请清除 `localhost:3000` 的站点数据，然后重新登录。其他设置问题请参阅[设置技能中的故障排查指南](./skills/nvidia-ontology-setup/references/troubleshooting.md)。

## 示例

[Agent Knowledge Foundation 示例](https://github.com/NVIDIA/agent-knowledge-foundation-examples)展示 Auto Ontology 如何与其他 NVIDIA 工具协同，用于优化、检索和预测。

## 参与贡献

欢迎贡献缺陷修复、连接器、文档和示例。提交 Pull Request 前，请阅读 [贡献指南](https://github.com/NVIDIA/auto-ontology/blob/main/CONTRIBUTING.md)。

若要将智能体平台、应用或存储提供方集成到 Auto Ontology，请[提交集成请求](https://github.com/NVIDIA/auto-ontology/issues/new?template=integration.yml)。

## 参考文档

| 主题 | 文档 |
| --------------------------------------- | ---------------------------------------------------- |
| 服务、端口和使用 Helm 的 Kubernetes 部署 | [DEPLOYMENT.md](./DEPLOYMENT.md) |
| 架构和流水线步骤 | [docs/architecture.md](./docs/architecture.md) |
| 连接、作用域和 Vault | [docs/connections.md](./docs/connections.md) |
| 认证、SSO 和 API token | [docs/authentication.md](./docs/authentication.md) |
| 对话 API | [docs/conversation-api.md](./docs/conversation-api.md) |
| MCP 服务器 | [docs/mcp.md](./docs/mcp.md) |
| REST API | [docs/openapi/auto-ontology-api.json](./docs/openapi/auto-ontology-api.json) |

## 许可证

Auto Ontology 根据 [Apache License 2.0](./LICENSE) 授权。
SPDX 标识符：`Apache-2.0`。

本仓库中由 NVIDIA 编写的每个源文件都带有以下形式的 SPDX 声明：

```text
SPDX-FileCopyrightText: Copyright (c) 2024-2026, NVIDIA CORPORATION & AFFILIATES.
All rights reserved.
SPDX-License-Identifier: Apache-2.0
```

Auto Ontology 使用的第三方开源组件及其上游许可证和项目 URL，列于 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)。容器镜像中添加的组件则单独列于 [`CONTAINER_THIRD_PARTY_NOTICES.md`](./CONTAINER_THIRD_PARTY_NOTICES.md)。

## 声明与免责声明

声明与免责声明：本软件会自动检索、访问或交互外部材料。此类检索到的材料不随本软件一同分发，且仅受各自独立的条款、条件和许可证约束。你有责任查找、审阅并遵守所有适用的条款、条件和许可证，并验证任何检索材料对于你的特定用途是否安全、完整且适用。本软件按“原样”提供，不附带任何形式的保证。作者不对任何检索材料作出陈述或保证，也不对因使用或无法使用本软件或任何检索材料而产生的损失、损害、责任或法律后果承担责任。使用本软件及检索材料的风险由你自行承担。

Auto Ontology 在运行时交互的外部材料：

- 你配置的模型端点，默认包括 NVIDIA API catalog（`integrate.api.nvidia.com`、`ai.api.nvidia.com`），并受各提供商和模型的条款约束。
- 仅在设置 `KUMO_RFM_API_URL` 时使用的 KumoRFM 服务，并受 Kumo 的条款约束。
- 你的源数据库，并受你与相应系统之间协议的约束。

## 安全

请按照 [SECURITY.md](./SECURITY.md) 中的说明报告安全漏洞。

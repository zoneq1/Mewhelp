# MewHelp — 电商智能客服 Agent

MewHelp 是一个基于大模型与 LangGraph 的电商智能客服系统：既能回答订单、物流、退换货政策等问题，也能按需调用工具、进入退款或工单子流程；后台提供知识库管理、数据飞轮、可观测与成本分析，以及主题分类器辅助运营。

## 主要能力

- **对话与结构化提取**：SSE 流式回复、多轮会话、从售后描述中提取订单号 / 诉求类型 / 期望方案
- **工具调用**：Function Calling 接入业务工具，查询订单与物流、检索 FAQ、创建工单或发起退款
- **知识库**：文档切块、嵌入、MySQL 与 Milvus 双写、从历史对话中挖掘问答对、增量补向量
- **混合检索**：向量 + BM25 + RRF 融合、重排、Query 改写与多策略效果评估
- **LangGraph 编排**：意图识别、指代消解、强制检索、ReAct Agent，以及订单选择 / 工单确认 / 退款表单的中断与恢复
- **上下文管理**：滑动窗口、滚动摘要、上下文预算分配与前缀缓存优化
- **工具系统**：内置工具注册表、MCP 客户端动态发现（物流 / 售后两台独立 Server）、统一执行引擎与审计日志
- **可观测与数据飞轮**：Langfuse 链路追踪、按意图的 token 成本账、低置信度问题池、待审队列、评估趋势与置信度阈值校准
- **主题分类器**：RoBERTa 多标签微调、阈值扫描、ONNX 导出与轻量推理服务

## 技术栈

FastAPI + LangGraph / LangChain + SQLAlchemy / MySQL + Milvus + Langfuse。

聊天、嵌入、重排三组上游各自直连，没有网关层。模型名和地址都在 `.env` 中配置（`CHAT_*` / `EMBED_*` / `RERANK_*` 三组），换供应商、换模型不需要改代码。

## 快速开始

```bash
cp .env.example .env      # 填 CHAT_* / EMBED_* / RERANK_* 三组
docker compose up -d      # 启动 MySQL / Milvus / etcd / MinIO
make seed                 # 灌入 FAQ 测试数据
make kb-build             # 文档切块并写入 MySQL
make kb-vectorize         # 生成向量并写入 Milvus
make dev                  # 依赖容器 + MCP :8101/:8102 + 应用 :8000
```

浏览器打开 <http://localhost:8000> 即可使用聊天页。更完整的配置、部署与排障说明见 `DEPLOY.md`，全部可用目标见 `make help`。

## 目录结构

| 路径 | 说明 |
| - | - |
| `app/api/` | HTTP 入口：聊天、Agent、知识库录入、审核、验收页、成本看板 |
| `app/graph/` | LangGraph 编排：`state` 状态、`nodes` 节点、`routing` 分流规则、`build` 组装 |
| `app/core/` | 单点能力：上游客户端、检索、重排、意图、指代消解、摘要、置信度、飞轮、可观测 |
| `app/kb/` | 知识入库：切块、嵌入、双写 MySQL 与 Milvus、去重、从对话中挖掘问答对 |
| `app/tools/` | 工具系统：内置 `@tool`、MCP 客户端、注册表、统一执行引擎 |
| `app/db/` | 数据表模型与仓储 |
| `app/static/` | 前端页面：聊天、知识库录入、飞轮待审、观测与成本、主题分布、分类器验收 |
| `mcp_servers/` | 两台业务 MCP Server（物流与售后），独立进程运行 |
| `sql/` | 建表与迁移脚本，容器首次启动按文件名顺序自动执行 |
| `scripts/` | 建库、评估、微调、数据治理等离线脚本 |
| `docs/design/` | 设计说明与迭代记录 |
| `primer/` | 入门示例：大模型调用、工具使用、LangChain 与 LangGraph 基础 |

## 功能验证

`make test` 运行全部单元测试，不依赖真实模型。需要外部服务在线的验证命令可以通过 `make help` 查看，常用入口如下：

| 功能 | 验证命令 |
| - | - |
| 对话与结构化提取 | `make eval` |
| 业务工具与 Function Calling | `make eval-agent` |
| 知识库构建与检索 | `make kb-build` `make kb-vectorize` `make eval-retrieval` |
| 混合检索与重排 | `make smoke-rag` `make eval-rag` |
| 中断与恢复流程 | `make smoke-interrupt` |
| 可观测与数据飞轮 | `make langfuse-up` `make flywheel` `make eval-flywheel` `make cost-report` |
| 主题分类器 | 语料、训练、评测、导出与推理服务目标见 `make help` |

各命令的前置条件（哪些服务需要先启动、哪些表需要先创建）以 `DEPLOY.md` 与 `Makefile` 注释为准。

## 端口

| 端口 | 用途 |
| - | - |
| 8000 | 应用 |
| 8101 / 8102 | 业务 MCP Server（物流 / 售后） |
| 8110 | 主题分类器推理服务（`make classifier-up` 之后） |
| 3000 | Langfuse（`make langfuse-up` 之后） |
| 19530 | Milvus |

主要页面：`/` 聊天、`/kb` 知识库录入、`/review` 飞轮待审、`/observability` 观测与成本、`/topics` 主题分布、`/acceptance` 分类器验收。

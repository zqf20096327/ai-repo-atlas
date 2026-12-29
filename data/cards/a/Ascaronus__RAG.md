# Ascaronus/RAG

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Ascaronus/RAG) · [官网](https://ragengine.dev/) · 个人维护

**面向开发者的本地检索式知识库：对代码/任务/用例做语义搜索**

基于 Qdrant 的自托管检索栈：索引 GitHub/GitLab 仓库、YouTrack/Jira 工单、TCMS 测试用例、Confluence、日志与网页，通过 REST API 或 MCP 服务器返回相关片段。严格只做检索不含 LLM，采用稠密向量+BM25 混合搜索经 RRF 融合，每 5 分钟增量索引，含去重、自适应分块、查询缓存、2048 token 响应预算、HMAC webhook 通知、Prometheus 指标与备份脚本。五个服务经 docker compose 部署，纯 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：稠密向量+BM25 经 RRF 融合，附带路径匹配加分
- 内置 MCP 服务器，供 OpenCode、Claude、Cursor 等 MCP 客户端接入
- 可插拔数据源：git、YouTrack、Jira、Kiwi TCMS、Confluence、日志、网页
- 增量索引与指纹去重，仅重建 sha256 变化的文件

## 适用场景

- 让编码 agent 通过 MCP 检索公司代码库与工单上下文
- 自托管语义搜索团队代码、issue 与测试用例
- 只取可溯源片段、不引入 LLM 生成的知识库场景

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Vector search over indexed sources. **Strictly retrieval-only, no LLM**: it only returns relevant fragments from you
> L36: - **Two access protocols** — REST API (`POST /search`, `POST /status`, `GET /metrics`) and an MCP server for agents
> L25: The stack indexes your code (GitHub/GitLab), tracker issues (YouTrack, Jira), TCMS test cases, Confluence, log file

## 星数曲线

```mermaid
xychart-beta
    title "Ascaronus/RAG 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 15
    line [3, 14, 14]
```

2026-12-10 3 → 2026-12-29 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `e8ffc1f07d97` · [字段定义](../../DATASET.md)*

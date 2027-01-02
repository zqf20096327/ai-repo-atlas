# loootai/looot

⭐ 218 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/loootai/looot) · [官网](https://looot.ai) · 组织维护

**给 AI agent 接入 4,500+ 数据 API 的连接器路由网关**

looot 提供一组 JSON 格式的连接器定义与零依赖运行引擎，让 agent 通过 MCP、CLI 或 HTTP 调用 4,500+ 数据 API（来自 330+ 供应商），使用统一 API key 与预付费余额，调用前显示价格并可在无结果时切换供应商。仓库可 fork 后用自有 provider key 本地运行连接器，或按 connector-format 规范以一个 pull request 新增数据 API；离线检查覆盖 schema 校验、fixture 回放与密钥泄漏检测。托管目录与欢迎额度（$2）由 looot.ai 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4,500+ 数据 API、330+ 供应商的托管目录，统一 API key 与预付费余额
- 连接器为纯 JSON 定义，运行器零外部依赖，可在本地离线校验
- 通过 MCP、CLI 或 HTTP 接入 agent
- 提供 AGENTS.md 流程支持由编码 agent 编写新连接器

## 适用场景

- 让 agent 通过一个入口调用多家数据 API
- 为新的数据 API 贡献一个连接器定义
- 在 CI 中用合成 fixture 离线测试连接器

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Give your agent a wallet with 4,500+ APIs to spend it on. Start with $2 free.**
> L82: The hosted catalog lists 4,500+ data APIs from 330+ providers. Connect through MCP, the CLI, or HTTP to use one API

## 星数曲线

```mermaid
xychart-beta
    title "loootai/looot 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 237
    line [22, 23, 28, 29, 31, 130, 147, 159, 168, 177, 182, 189, 197, 201, 203, 204, 213, 215, 218, 218]
```

2026-12-10 22 → 2027-01-02 218（+196）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5e56c9b6beda` · [字段定义](../../DATASET.md)*

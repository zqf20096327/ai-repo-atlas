# Gi-Tuu/yai-agent-core

⭐ 13 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Gi-Tuu/yai-agent-core) · [官网](https://pypi.org/project/yai-agent-core/) · 个人维护 · 中文 README

**给已有 Python 软件嵌入自适应 Agent 内核**

一个进程内嵌入式的 Agent 内核：宿主把已有的普通函数交给它，内核自动内省生成工具规格，按任务在 direct/react/plan/clarify 间自适应路由，每次决策以事件流对外发出。内核本体零第三方硬依赖，MCP、OpenAPI、浏览器与桌面为可选适配器；模型接入走 OpenAI 兼容或 Anthropic 适配器，支持权限审批、能力缺口发现、长期记忆与离线评测。Python 3.11+，提供桌面灵动岛薄壳与可选自托管 HTTP API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 已有 Python 函数经 type hints + docstring 内省自动变为工具
- 任务自适应路由到 direct/react/plan/clarify，全程事件可审计
- 内核零第三方硬依赖，MCP/OpenAPI/桌面等为可选适配器
- 10 个可替换 SPI 契约（Model/Policy/Discovery/Sandbox 等）

## 适用场景

- 给现有 Python 应用低成本加上 Agent 能力而不被平台锁定
- 让 AI 调用软件的真实业务功能而非通用闲聊
- 需要自托管、可内嵌、部件可替换的 Agent 运行时
- 边做边学 Agent 内部原理（逐行讲义与决策审计）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: > 进程内嵌入式、**自适应**的 Agent 内核 —— **Agent 世界的 SQLite**。
> L89: YAI 不是又一个聊天机器人，也不是让你照着教程拼装的 Agent 框架。它是一个**跑在你软件进程里的内核**：
> L91: - 你把软件里**本来就存在的普通函数**交给它（或接入 MCP / OpenAPI）；

## 星数曲线

```mermaid
xychart-beta
    title "Gi-Tuu/yai-agent-core 星数(近 7 点)"
    x-axis ["2026-10-23", "2026-10-24", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 8, 10, 11, 12, 13, 13]
```

2026-10-23 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5419e86ed1db` · [字段定义](../../DATASET.md)*

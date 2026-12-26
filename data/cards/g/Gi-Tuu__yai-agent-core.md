# Gi-Tuu/yai-agent-core

⭐ 13 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Gi-Tuu/yai-agent-core) · [官网](https://pypi.org/project/yai-agent-core/) · 个人维护 · 中文 README

**可嵌入 Python 宿主的自适应 Agent 内核，函数即工具**

以进程内库形式提供的嵌入式 Agent 内核：宿主把已有 Python 函数交给内核，内核自动内省生成 JSON Schema 工具规格，任务按 direct/react/plan/clarify 自适应路由，并以统一事件流输出每个决策。内核本体零第三方硬依赖，MCP Client、OpenAPI 解析、HTTP API（FastAPI）、桌面浮窗薄壳均为可选适配器；权限三档、参数级审批、子员工委派、父子核联邦、长期记忆与 OpenTelemetry tracing 等能力多数默认关闭。提供 pip 安装、官方 PyPI 发布与自托管镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 函数 type hints + docstring 自动生成工具规格，无需写 Agent Loop
- 任务自适应路由到 direct/react/plan/clarify，决策全程事件化可审计
- 内核零第三方硬依赖，MCP/OpenAPI/HTTP/桌面壳均为可选适配器
- 十个可替换 SPI 契约（Model/Memory/Policy/Sandbox 等），自带离线 eval harness

## 适用场景

- 给已有 Python 软件低成本加上 Agent 能力而不引入独立服务
- 让 AI 调用软件的真实业务函数而非通用闲聊
- 需要自托管、各部件可替换且决策可审计的 Agent 运行时
- 通过 MCP/OpenAPI 接入外部工具源并按能力缺口按需发现

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: > 进程内嵌入式、**自适应**的 Agent 内核 —— **Agent 世界的 SQLite**。
> L89: YAI 不是又一个聊天机器人，也不是让你照着教程拼装的 Agent 框架。它是一个**跑在你软件进程里的内核**：
> L121: |**自适应路由**|任务路由到 `direct / react / plan / clarify`；LLM 分类异常自动回退规则，工具不足时发出 `capability_missing`，决策全程可审计|

## 星数曲线

```mermaid
xychart-beta
    title "Gi-Tuu/yai-agent-core 星数(近 7 点)"
    x-axis ["2026-10-18", "2026-10-24", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 14
    line [3, 8, 10, 11, 12, 13, 13]
```

2026-10-18 3 → 2026-12-26 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `f85ccd08f1b1` · [字段定义](../../DATASET.md)*

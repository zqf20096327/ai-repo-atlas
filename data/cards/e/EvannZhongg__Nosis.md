# EvannZhongg/Nosis

⭐ 124 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/EvannZhongg/Nosis) · 个人维护 · 中文 README

**本地自主运行的长期个人 agent 运行时，支持记忆与自动化**

开源轻量级个人 agent 应用，提供本地工作区操作、人工审批、会话持久化、上下文管理、长期记忆、计划与子 agent、自动化任务，以及 Skill/Plugin/MCP 扩展机制。前端形态包括 TUI、GUI 和飞书消息接入，三者通过独立 Bridge 进程与 agent_runtime 通信，核心机制在 agent_core 中实现。会话事件写入 JSONL 日志支持恢复，权限分 ask/workspace/full 三档，Linux 沙箱依赖 bubblewrap，从源码安装需要 Python、Node.js、uv 与 Rust 工具链。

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

- 三档权限沙箱执行（Ask for approval / Workspace Access / Full Access）
- 桌面自动化：截图、鼠标键盘控制、启动应用与打开 URL
- 全局与工作区级长期记忆，支持时间/MCP 事件/工作区探测触发的自动化
- TUI、GUI、飞书三种前端共享会话状态，通过 Bridge 协议接入

## 适用场景

- 在个人电脑上运行一个能记住上下文并持续工作的 agent
- 通过飞书远程指挥本机 agent 执行任务并审批操作
- 构建第三方前端接入 nosis-bridge 的 stdio 协议或 TypeScript SDK

## 场景标签

`AI 助手` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: Nosis is an open-source, lightweight personal agent application. It provides local workspace operations, human appro
> L15: - `agent_core` provides frontend-agnostic agent mechanisms.
> L17: - Bridge runs as a standalone process and is the only channel through which a frontend drives the Runtime.

## 星数曲线

```mermaid
xychart-beta
    title "EvannZhongg/Nosis 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 122 --> 130
    line [129, 123, 124, 124]
```

2026-12-02 129 → 2027-01-01 124（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b48cfba268b7` · [字段定义](../../DATASET.md)*

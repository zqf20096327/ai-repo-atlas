# EvannZhongg/Nosis

⭐ 124 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/EvannZhongg/Nosis) · 个人维护 · 中文 README

**本地优先的个人 Agent 运行时：记忆、计划与自主执行任务**

开源轻量级个人 Agent 应用，核心为 agent_core（前端无关的 Agent 机制）与 agent_runtime（读取配置组装可运行实例），通过 Bridge 进程以换行分隔 JSON 协议连接 TUI、GUI 与飞书三种前端。提供三级权限预设的本地受控执行、桌面自动化、网页研究、JSONL 会话日志与可恢复会话、长期记忆、基于时间/MCP 事件/工作区探针的自动化，以及 Skill/Plugin/MCP 扩展系统。安装要求 Python>=3.11、Node.js>=22、uv，源码安装另需 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级权限预设（审批/工作区/完全访问）控制本地 Shell 执行
- 桌面自动化：截图、鼠标键盘、启动应用与打开 URL
- JSONL 追加式会话日志支持会话恢复，TUI 与 GUI 共享会话
- 全局与工作区级长期记忆及多种触发方式的自动化

## 适用场景

- 在本地机器上运行一个长期在线、可自主执行任务的个人助手
- 通过飞书远程下发任务并审批 Agent 操作
- 让 Agent 观察并操作桌面完成自动化流程
- 通过 Skill/Plugin/MCP 扩展 Agent 能力

## 场景标签

`AI 助手` `Agent 记忆` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L7: Nosis is an open-source, lightweight personal agent application. It provides local workspace operations, human appro
> L22: - **Controlled local execution**: A session supports three permission presets — `Ask for approval`, `Workspace Acce

## 星数曲线

```mermaid
xychart-beta
    title "EvannZhongg/Nosis 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 122 --> 130
    line [129, 123, 124, 124]
```

2026-12-03 129 → 2027-01-02 124（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7e66150ad6b3` · [字段定义](../../DATASET.md)*

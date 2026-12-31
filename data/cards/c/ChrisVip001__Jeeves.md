# ChrisVip001/Jeeves

⭐ 96 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**基于本地文件与工具的通用个人 agent 引擎**

以 Rust 编写的开源通用个人 agent：用户提供目标，模型自行决定读取、修改、验证的步骤；工作台通过单一 bash 工具调用本地命令、可信技能与 MCP 服务，记录命令回执与文件 diff，效果不确定时暂停待审。本地服务支持提醒、文件比较与重启后的跟进恢复，偏好记忆可按来源与修订管理并跨会话失效。macOS/Linux 需 Rust 1.100+、Cargo、Git、Bash 从源码构建；桌面端需 Node.js 22.12+ 本地编译。MIT 许可。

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

- 单工具 bash 沙盒式工作台，可组合命令、按需读取技能、调用 MCP 服务
- 本地服务执行跟进任务，重启后自动补齐且无需调用模型
- 命令回执、模型回复与文件 diff 分开记录，效果不确定时暂停复审
- 偏好记忆带来源与修订，纠正或遗忘使早前共享失效

## 适用场景

- 让 agent 在本地项目中改代码、跑测试并检查 diff
- 设置周期性任务与提醒，重启后自动恢复跟进
- 在受限隔离环境中托管不信任项目的执行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **Jeeves is an open-source, general-purpose personal agent that works with your local files and tools, then follows 
> L62: The Rust kernel connects a model to an environment and pairs each call with its result. An environment offers zero 
> L31: On macOS or Linux, install Rust 1.100 or later, Cargo, Git and Bash. Clone this repository, then run these commands

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-09", "2026-12-25", "2026-12-31"]
    y-axis "stars" 95 --> 114
    line [112, 113, 112, 96, 96]
```

2026-12-02 112 → 2026-12-31 96（-16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d4e14a982a78` · [字段定义](../../DATASET.md)*

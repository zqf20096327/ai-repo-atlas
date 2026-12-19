# AlekseiUL/humanlike

⭐ 25 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/AlekseiUL/humanlike) · 个人维护

**给对话式 AI 代理提供确定性行为、记忆与隐私控制层**

Python 库形式的对话代理行为规划层：对每轮用户输入做确定性 RU/EN 路由，选择认知/社交模式，生成带预算上限的上下文与行为计划，返回带隐私标注的元数据；模型调用、工具、传输与策略执行由宿主系统负责。核心运行时离线、仅用 Python 标准库、不调用 LLM。提供 CLI 命令（route/doctor/eval/export-plugin）、Python API 与 Hermes 插件导出；持久化记忆为 POSIX-only 本地 SQLite，需显式一次性确认。公开 beta（0.4.0），API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性 RU/EN 路由与有界上下文计划，核心运行时不调用 LLM 与网络
- 可选的证据感知 SQLite 记忆，写入需宿主显式确认，支持纠正/遗忘/撤销
- 44 案例离线一致性测试套件与 JSON CLI 命令
- Hermes 参考插件，提供 pre/post LLM 调用等钩子

## 适用场景

- 为对话代理统一管理语气、人格与重复控制
- 在代理中加入需用户显式同意的本地记忆与遗忘机制
- 对代理路由与隐私行为做离线一致性验证

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L22: Humanlike is a behavioral planning layer for AI agents. It classifies each turn, selects a social and cognitive mod
> L72: Humanlike is not a model, chatbot UI, autonomous agent host, network service, or complete model-safety system. It d

## 星数曲线

```mermaid
xychart-beta
    title "AlekseiUL/humanlike 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-15", "2026-12-19"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-20 24 → 2026-12-19 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c05c227c897c` · [字段定义](../../DATASET.md)*

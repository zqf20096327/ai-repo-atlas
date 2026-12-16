# agent0ai/a0lite

⭐ 242 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/agent0ai/a0lite) · [官网](https://agent-zero.ai) · 组织维护

**极简终端 AI 编码 agent：单工具、零依赖运行**

将 Agent Zero 的扩展系统、插件与代码执行机制重构成最小化的终端 agent：仅以终端作为唯一工具，依赖 Python 标准库运行（要求 Python 3.12+），系统提示词含工具与技能共 552 tokens。支持多层级设置（全局/项目/文件夹，就近生效），扩展可包装或替换核心函数并相互扩展，无遥测。README 给出安装脚本与 pip 两种安装方式，并用 25 项任务、4 个模型与 Pi、Claude Code 等对比了内存与 token 用量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 唯一工具为终端，零外部依赖，基于 Python 标准库运行
- 系统提示词（含工具与技能）共 552 tokens，任务峰值内存 34 MiB
- 187 个可扩展函数，扩展可包装/替换核心函数并相互扩展
- 支持全局/项目/文件夹三级配置，就近设置优先

## 适用场景

- 在终端中执行调试、开发与日常任务
- 服务器管理与系统运维的轻量 agent 场景
- 需要极小内存占用与零运行时依赖的环境

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L17: Agent Zero’s extension system, plugins and code execution, rebuilt into the smallest possible terminal agent.
> L20: - **Zero runtime dependencies.** A0 Lite runs on the Python standard library.
> L27: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "agent0ai/a0lite 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 193
    line [13, 32, 40, 177]
```

2026-12-13 13 → 2026-12-16 177（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `adf9f49c7197` · [字段定义](../../DATASET.md)*

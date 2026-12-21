# agent0ai/a0lite

⭐ 357 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/agent0ai/a0lite) · [官网](https://agent-zero.ai) · 组织维护

**极简终端 AI agent：在终端执行任务的命令行助手**

将 Agent Zero 的扩展系统、插件与代码执行机制重构为小型终端 agent。核心设计是仅以终端作为唯一工具，运行于 Python 标准库之上、零运行时依赖。支持全局/目录/会话三级配置，扩展可包装或替换核心函数并可相互扩展；声明无遥测。README 提供安装脚本、pip 与源码三种安装方式，并附与 Pi、Codex CLI、Claude Code 的任务通过与 token 消耗对比数据。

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

- 单一工具设计：仅使用终端执行任务
- 零运行时依赖，基于 Python 标准库运行
- 扩展可包装/替换核心函数并相互扩展
- 全局、目录、会话三级配置，就近生效

## 适用场景

- 在终端中让 agent 代为完成开发任务
- 在低内存设备或 iPhone 上运行终端 agent
- 以插件方式定制或替换 agent 的核心行为

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L17: Agent Zero’s extension system, plugins and code execution, rebuilt into the smallest possible terminal agent.
> L19: - **One tool, the terminal.** More efficiency, freedom, power.
> L20: - **Zero runtime dependencies.** A0 Lite runs on the Python standard library.

## 星数曲线

```mermaid
xychart-beta
    title "agent0ai/a0lite 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 391
    line [13, 32, 40, 177, 242, 305, 322, 344, 357]
```

2026-12-13 13 → 2026-12-21 357（+344）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b3bcdb8cfdfb` · [字段定义](../../DATASET.md)*

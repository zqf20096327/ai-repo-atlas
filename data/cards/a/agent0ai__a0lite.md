# agent0ai/a0lite

⭐ 391 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/agent0ai/a0lite) · [官网](https://agent-zero.ai) · 组织维护

**极简终端 AI 编码代理：单工具、零依赖跑开发任务**

Agent Zero Lite 是一个终端内运行的 AI 代理，将 Agent Zero 的扩展系统、插件与代码执行机制重构为最小实现：仅提供一个工具（终端），零运行时依赖，仅用 Python 标准库即可运行。支持全局/目录/会话三级配置，扩展可包装或替换核心函数。通过 shell 脚本、pip 或 git clone 安装，Windows 需在 WSL 内运行；README 自附与 Pi、Codex CLI、Claude Code 的任务通过数与内存/令牌消耗对比数据。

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

- 仅以终端为唯一工具的极简 agent 架构
- 零运行时依赖，基于 Python 标准库运行
- 扩展可包装或替换核心函数并互相扩展
- 全局/目录/会话三级设置，就近生效

## 适用场景

- 在终端里让 AI 代理完成编码与系统任务
- 在低内存设备上运行 AI 代理
- 以插件方式定制自己的终端 agent 行为

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: # Agent Zero Lite - smaller than Pi, more extensible
> L19: - **One tool, the terminal.** More efficiency, freedom, power.
> L30: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "agent0ai/a0lite 星数(近 20 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 428
    line [13, 32, 40, 177, 242, 305, 322, 344, 357, 366, 367, 369, 371, 373, 378, 382, 385, 389, 391, 391]
```

2026-12-13 13 → 2027-01-02 391（+378）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `bff88dfd26fb` · [字段定义](../../DATASET.md)*

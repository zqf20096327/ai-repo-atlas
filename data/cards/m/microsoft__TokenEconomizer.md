# microsoft/TokenEconomizer

⭐ 9,305 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/TokenEconomizer) · 组织维护

**给编码 agent 降本的开源插件：按仓库经验削减会话浪费**

面向 Claude Code、Codex、GitHub Copilot CLI 与 Pi 的插件（另支持多个实验性宿主），通过三种机制降低编码 agent 在常用仓库中的运行成本：micro-skills 记录仓库构建/命令事实并注入会话开头；tool pruning 在工具连续未被使用后经 agent 自身设置移除；failure-loop intervention 由 judge 模型检测卡住的回合并注入改向提示，不主动终止回合。无需自身 API key，模型调用经宿主 agent 计费，学习内容存于本机 ~/.tokeneconomizer。各机制可独立开关，插件失败时会话照常进行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- micro-skills：跨会话累积仓库事实，经三次会话确认后注入、被反驳时撤下
- tool pruning：按使用统计移除长期未用工具，一条命令可恢复
- failure-loop intervention：judge 模型检测失败循环并注入改向提示
- 支持 Claude Code/Codex/Copilot CLI/Pi 及六个实验性宿主，无需独立 API key

## 适用场景

- 在同一仓库反复使用编码 agent 时降低重复成本
- 裁剪团队工作流中从不被使用的工具定义
- 拦截 agent 反复撞同一报错的卡住回合

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L33: TokenEconomizer makes coding agents cheaper to run in the repositories you work in often,
> L57: TokenEconomizer is a plugin for **Claude Code**, **Codex**, the **GitHub Copilot CLI** and **Pi**,
> L102: You need one of these agents, signed in any way it supports, and Python 3.10 or newer on

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TokenEconomizer 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 6935 --> 9450
    line [7144, 7487, 7656, 7771, 7842, 7903, 7955, 8030, 8113, 8145, 8167, 8204, 8243, 8281, 8324, 8338, 8369, 8396, 8430, 8455, 8508, 8750, 8886, 8988, 9083, 9241]
```

2026-11-17 7,144 → 2026-12-16 9,241（+2,097）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f36e51b3f9aa` · [字段定义](../../DATASET.md)*

# microsoft/TokenEconomizer

⭐ 9,452 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/TokenEconomizer) · 组织维护

**为编码 agent 插件式削减重复会话成本的运行控制工具**

一个面向编码 agent 的插件：从同一仓库的历史会话中学习，通过微技能记忆仓库运行事实、裁剪长期未用工具、以及失败循环介入（judge 模型判断卡死后注入改向提示）三类机制降低后续会话成本。不改动 agent 本身的模型与代码，插件自身的模型调用走宿主 agent 的登录计费。支持 Claude Code、Codex、GitHub Copilot CLI 与 Pi，另有 7 个实验性宿主；学习数据仅存本机 ~/.tokeneconomizer。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微技能：跨会话记忆仓库构建/测试命令等事实，三次会话确认才注入
- 工具剪枝：未用工具经 p=10/m=2/s=5 规则后从下一会话移除
- 失败循环介入：judge 模型判定卡死后注入改向提示，每轮最多 r=1 次
- 经 277 个 SWE-Bench 任务测量各仓库×组合成本下降 5–40%

## 适用场景

- 在常用仓库中反复使用 Claude Code/Codex 等编码 agent 时控制 token 开销
- 减少 agent 每次会话重复摸索构建命令与测试方式的浪费
- 发现 agent 卡在同一错误循环时获得改向提示

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L33: TokenEconomizer makes coding agents cheaper to run in the repositories you work in often,
> L57: TokenEconomizer is a plugin for **Claude Code**, **Codex**, the **GitHub Copilot CLI** and **Pi**,
> L106: You need one of these agents, signed in any way it supports, and Python 3.10 or newer on

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TokenEconomizer 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 7484 --> 9557
    line [7656, 7771, 7842, 7903, 7955, 8030, 8113, 8145, 8167, 8204, 8243, 8281, 8324, 8338, 8369, 8396, 8430, 8455, 8508, 8750, 8886, 8988, 9083, 9241, 9305, 9385]
```

2026-11-19 7,656 → 2026-12-18 9,385（+1,729）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6f0eae34572a` · [字段定义](../../DATASET.md)*

# AndrewDryga/coop

⭐ 100 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/AndrewDryga/coop) · [官网](http://coop.dryga.com/) · 组织维护

**在受限沙箱容器中运行 coding agent 的工具**

co:op 把 Claude Code、Codex、Gemini CLI、Grok 等 coding agent 放进 Docker 容器里运行：只挂载当前项目目录，隐藏 SSH 密钥、.env、API 令牌与 Git 凭据，网络默认过滤为仅可达 AI 提供方与已批准域名。提供任务队列（coop loop 无人值守逐任务运行）、本地 fork 审阅合并、多账号与模型预设切换、usage 统计、模型评测，以及 Zed/ACP 编辑器接入。依赖 Docker，提供 curl 安装脚本与单个静态二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 容器内运行多个主流 coding agent，隐藏密钥与凭据并默认过滤网络
- 任务队列与 coop loop 无人值守运行，每任务用新 agent 避免上下文填满
- 本地 fork 机制：agent 在临时克隆中工作，合并前按 PR 方式审阅
- 多账号/模型预设与用量上限自动切换、评测对比

## 适用场景

- 让 agent 整夜处理积压的编码任务而不接触本地密钥
- 大型重构先在 fork 中由 agent 完成，审阅后再合并
- 比较不同模型或预设在同一批任务上的表现

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L14: co:op runs the agent in a box: a container with your project mounted inside and nothing else of
> L53: co:op runs on macOS and Linux and needs Docker. `coop` is one static binary. To build it from
> L136: approach it. `coop loop` works through the queue unattended, with a fresh agent for every task, so

## 星数曲线

```mermaid
xychart-beta
    title "AndrewDryga/coop 星数(近 13 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-06"]
    y-axis "stars" 21 --> 122
    line [29, 60, 54, 109, 114, 108, 105, 104, 101, 102, 101, 100, 100]
```

2026-11-06 29 → 2026-12-06 100（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6a90fc3c966d` · [字段定义](../../DATASET.md)*

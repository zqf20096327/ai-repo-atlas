# hud-evals/hud-python

⭐ 339 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hud-evals/hud-python) · [官网](https://www.hud.ai) · 组织维护

**为 AI agent 构建强化学习环境与评测的平台 SDK**

HUD 提供构建 RL 环境与运行评测的 Python SDK 和 CLI：定义环境、编写任务，通过 tasks.setup/tasks.grade 协议在任意模型上运行评测并返回奖励，rollout 记录为 trace。环境暴露 ssh/mcp/cdp/rfb 四类能力，配合 harness 接入 agent；内置 Claude Code、Codex 等 harness，可打包镜像通过 hud deploy 部署到平台远程运行。需在 hud.ai 获取 API key；企业定制需联系团队。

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

- 协议优先：环境与 agent 仅交换 tasks.setup 与 tasks.grade
- 四类能力协议：ssh/mcp/cdp/rfb（含 VNC 计算机操作）
- hud deploy 打包镜像并注册，支持 hosted 远程评测
- 每个 rollout 记录为 trace，可在平台对比模型

## 适用场景

- 为 coding/browser/computer-use agent 构建可复用的 RL 训练环境
- 在多个模型上批量运行同一任务集并对比结果
- 编写一次任务模板生成整个数据集的变体

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3: HUD is a platform for building RL environments for AI agents, across coding, browser, and computer-use. Define an en
> L46: HUD is **protocol-first**. An agent and an environment exchange just two things: **`tasks.setup`**, which returns t
> L97: |**`mcp`**|Tools over the Model Context Protocol|

## 星数曲线

```mermaid
xychart-beta
    title "hud-evals/hud-python 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 319 --> 340
    line [320, 323, 327, 328, 329, 330, 329, 330, 331, 333, 335, 336, 338, 339, 339]
```

2026-11-07 320 → 2026-12-07 339（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d32db8880fc5` · [字段定义](../../DATASET.md)*

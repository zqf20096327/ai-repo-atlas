# diegopetrucci/the-last-harness

⭐ 39 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/diegopetrucci/the-last-harness) · 个人维护

**面向软件工程师的编码 agent 编排终端工具**

基于 Pi 构建的 CLI 编排工具：用户与 architect 主 agent 讨论并规划工作，规划经批准后由 developer、reviewer、test-runner 等子 agent 会话执行实现与自动评审，提供 rush、product、bug-hunter 等其他主 agent 角色。通过 shell 安装脚本分发并校验 SHA-256，支持自定义 skills、prompts、extensions 与子 agent，默认设置为长时间运行、多次预审的工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- architect-first 编排工作流：规划讨论后由子 agent 自动执行与评审
- oracle/contrarian/reviewer 在不同 provider 上运行以提供独立第二意见
- 支持自定义 skills、prompts、extensions 与项目级子 agent 定义
- 可选的 iPhone 会话镜像伴侣实验功能，默认关闭

## 适用场景

- 以规划-执行-评审分离的流程委托编码任务
- 通过多角色子 agent 自动完成工单实现与代码评审
- 在终端中集成 Anthropic、OpenAI Codex、xAI 等模型访问

## 场景标签

`编码 Agent` `代码审查` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: `tlh` (The Last Harness) is an opinionated harness built on top of Pi.
> L14: It achieves this via a custom orchestration workflow — you only interface with an architect, whom you engage as a s
> L86: TLH treats Anthropic, OpenAI Codex, and xAI as first-class direct providers. Bundled per-role model defaults are li

## 星数曲线

```mermaid
xychart-beta
    title "diegopetrucci/the-last-harness 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-26", "2026-12-07"]
    y-axis "stars" 36 --> 41
    line [37, 39, 40, 39, 39]
```

2026-11-07 37 → 2026-12-07 39（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `525403e3ead5` · [字段定义](../../DATASET.md)*

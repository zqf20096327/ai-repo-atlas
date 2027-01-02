# human-in-command/odea

⭐ 6 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/human-in-command/odea) · [官网](https://human-in-command.github.io/odea/) · 组织维护 · 中文 README

**自托管的协作工作区：让人类与 AI agent 共享线程协作**

Odea 定位为编排器（orchestrator）而非 agent：运行用户机器上已有的官方 CLI agent（Claude Code、Codex、Gemini CLI 等）与本地模型，让人类团队与多个 agent 在共享线程中协作。核心机制包括服务端强制执行的按项目 ZDR 规则、需人工决策的 For You 决策卡片、多格式交付物评审面板（Keep/Redo 逐块判定）、配额与订阅路由、免账号的访客网关。AGPL-3.0 许可，自托管，无需向 Odea 购买 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行官方未修改的 CLI agent 与本地模型（Ollama/vLLM/llama.cpp/OpenAI 兼容端点）
- 服务端强制执行的 ZDR 与订阅规则，阻止机密项目静默回退到未授权云
- For You 决策卡片仅呈现需人工判断的事项，附选项、置信度与风险
- 多格式 Review Deck 逐块评审，支持零账号访客链接加入线程

## 适用场景

- 让多个不同 CLI agent 与团队成员在同一项目线程中协作
- 机密客户项目限定只能跑本地模型或已标记 ZDR 的订阅
- 让非技术同事或外部评审者通过链接加入 AI 工作流
- 统一管理订阅、免费额度与本地模型的配额与回退顺序

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Odea is an orchestrator, not an AI agent: it sits above yours and gets them working together. It runs the official 
> L80: Odea runs the **official unmodified CLI binaries** installed on your machines with your own login, plus local model
> L86: |**Custom & third-party agents**|Any agent that can run a shell command (`odea` CLI) or poll the `/api/v3/*` HTTP A

## 星数曲线

```mermaid
xychart-beta
    title "human-in-command/odea 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-30 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2531e7a8f34a` · [字段定义](../../DATASET.md)*

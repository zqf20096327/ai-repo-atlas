# oomol-lab/wanta

⭐ 86 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/oomol-lab/wanta) · [官网](https://wanta.ai) · 组织维护 · 中文 README

**开源桌面 AI Agent 宿主：统一承载自有与外部 Agent、工具与工作应用连接**

基于 Electron 的跨平台桌面 Agent 宿主，以 OpenCode（pinned opencode-ai@1.19.4）作为内置 Agent 运行时，通过 BYOA 适配层接入 Claude Code、Codex、Grok（使用各自本地账号与配额）。宿主侧提供项目、本地工具、Skills、浏览器、知识访问、经 OpenConnector 生态的 1,400+ 应用连接（10,000+ 预置 Action 渐进发现）、权限规则、可见执行流与 artifacts 面板。可本地 BYOK 运行，也可接入 OOMOL 托管服务；定位为可 fork 定制的开源桌面 Agent 基础。要求 Node.js 22.22.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 OpenCode 运行时，BYOA 适配层接入 Claude Code/Codex/Grok 等外部 Agent
- 经 OpenConnector 连接 1,400+ 应用，10,000+ 预置 Action 渐进发现与执行
- 本地工具权限流、结构化提问、默认拒绝的适配器契约
- Artifacts 面板预览代码/文本/图片/PDF/Word/交互式表格

## 适用场景

- 用自己的 API key 在桌面端运行私有 Agent 处理本地文件与命令
- 让 Agent 通过已授权连接操作 Gmail 等工作应用并生成表格 artifacts
- fork 后替换提示词、工具、连接器与品牌，发布自有桌面 Agent 产品
- 团队共享 Connections/Skills 并按命名权限规则管控 Action 访问

## 场景标签

`编码 Agent` `工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: **An open desktop host for your models, your agents, your work apps, and your teams.**
> L171: Wanta uses OpenCode as the pinned runtime for the built-in Agent and supports external Agents through
> L44: Wanta is also a reusable open-source desktop foundation. Fork it, replace the prompt, tools,

## 星数曲线

```mermaid
xychart-beta
    title "oomol-lab/wanta 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-17", "2026-12-31", "2027-01-01"]
    y-axis "stars" 82 --> 87
    line [83, 84, 85, 86, 86]
```

2026-12-03 83 → 2027-01-01 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `998d8f4a0af1` · [字段定义](../../DATASET.md)*

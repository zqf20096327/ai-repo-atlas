# Yaseenkhatri/code-agent-desktop

⭐ 5 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Yaseenkhatri/code-agent-desktop) · 个人维护

**面向免费模型的本地桌面 AI 编码 Agent，自动切换提供商**

基于 Tauri + Rust + React 构建的桌面端 AI 编码代理，设计目标是在免费模型上运行：追踪各模型用量与限流，命中 rate limit 后自动切换到下一个模型（冷却状态跨重启保留），支持 Groq、OpenRouter、本地 Ollama 及最多 3 个 OpenAI 兼容提供商。安全机制包括逐文件 diff 审批、命令需确认、变更以独立 git 检查点记录支持一键撤销（依赖本机安装 Git），针对小模型做了 search/replace 编辑与纯文本工具调用适配。提供三平台安装包（未签名），也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 免费模型限流后自动切换到下一模型，冷却跨重启记忆
- 每次文件编辑以 diff 审批，命令需确认，独立 git 检查点一键撤销
- 支持任意 API key 自动识别提供商，最多 3 个 OpenAI 兼容 URL
- 本地运行，API key 存于操作系统 keychain

## 适用场景

- 用免费 Groq/OpenRouter key 或本地 Ollama 做日常代码修改
- 不希望代理直接改动仓库、需逐项审批的编码辅助
- 在无原生工具调用支持的小模型上运行编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A free, open-source AI coding agent for your desktop, **built to work well on free models**.
> L5: Bring a free Groq or OpenRouter key, run Ollama locally, or add any OpenAI-compatible provider. When one free model 
> L11: - **You stay in control:** every file edit is shown as a diff to approve, and every command asks first.

## 星数曲线

```mermaid
xychart-beta
    title "Yaseenkhatri/code-agent-desktop 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4ebed26ee21a` · [字段定义](../../DATASET.md)*

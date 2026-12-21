# hejiaz/native-ai-coordinator

⭐ 5 · TypeScript · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/hejiaz/native-ai-coordinator) · 个人维护

**用已有 AI 订阅账号协调多产品协作完成任务的 macOS 编排器**

在 macOS 上运行的桌面编排工具：用户选一个 AI 产品作为 planner，由它把整个会话分派给已登录 Chrome 中的 ChatGPT、Claude、Gemini、Grok、Kimi、GLM、DeepSeek 及 Mac 上的 Claude Code、Codex、Antigravity，结果以文件形式在文件夹间传递，planner 读取后决定下一步。不使用 API key，直接使用各产品自身的会话与额度；支持从 iPhone 通过 Tailscale 远程提交任务与查看进度。仅支持 Apple silicon macOS，浏览器产品页面变更可能导致失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- planner 将整个会话（含 Deep Research、Claude Cowork）分派给各产品而非单条 prompt
- 结果通过文件夹以文件交接，会话保持上下文可回访
- 无需 API key，使用用户自己已登录账号的普通会话
- iPhone 通过 Tailscale 远程发起与跟踪任务

## 适用场景

- 让多个 AI 产品分工完成调研-撰写-评审类任务
- Claude Code 卡住时自动引入 ChatGPT/DeepSeek 协助
- 在手机上提交任务并跟踪 Mac 上各会话的进展

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L17: It works with ChatGPT, Claude, Gemini, Grok, Kimi, GLM and DeepSeek in your signed-in Chrome (free tiers included),
> L46: You describe a task once. Your planner hands it to whole sessions: Gemini Deep Research writes evidence.md, Claude 
> L48: 1. **You give a task**, a folder and the products the planner may use.

## 星数曲线

```mermaid
xychart-beta
    title "hejiaz/native-ai-coordinator 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-21"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-21 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f4ca767d8b5a` · [字段定义](../../DATASET.md)*

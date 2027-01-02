# JayDev-27/claude-desktop-ditto

⭐ 15 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/JayDev-27/claude-desktop-ditto) · [官网](https://jaydev-27.github.io/claude-desktop-ditto/) · 个人维护

**macOS 工作区应用：运行多种编程 Agent 并审阅其产出**

基于 Tauri 2（Rust + React/TypeScript）构建的开源 macOS 桌面应用，提供 Chat 与 Code 两种模式：Chat 支持流式回复、文件/图片附件、分支对话、artifacts 与 Mermaid 图渲染；Code 以五种编程 harness（OpenCode 默认、Claude Code、Codex、DeepSeek Harness、Ditto Code）在用户项目中运行编码 Agent，内置 diff 行级评论回传聊天、任务列表、权限模式与会话恢复，另含 SSH/Codespace 远程会话、手机端 Remote Control、语音听写与像素宠物。提供 Apple silicon 磁盘映像下载，源码构建需 Node.js 22.12+ 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种编程 harness 接入：OpenCode（ACP 协议）、Claude Code、Codex、DeepSeek Harness、Ditto Code
- 模型接入覆盖 Ollama、LM Studio、OpenRouter、NVIDIA NIM、Gemini、DeepSeek 及自定义兼容端点
- diff 行级评论发送到聊天、可回滚到任意消息前的代码状态
- SSH 服务器或 GitHub Codespace 上的远程 Code 会话与手机遥控

## 适用场景

- 在一个桌面应用里同时使用多个编程 Agent 并审阅其改动
- 通过 Ollama 或 LM Studio 在本地运行模型聊天与编码任务
- 在 SSH 服务器上跑 Code 会话并用手机遥控
- 对 Agent 生成的 diff 逐行评论并回传给聊天继续迭代

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Chat with local or hosted models, run coding agents in your projects, and review their work in one macOS app.**
> L31: |**Five coding harnesses**|Use OpenCode, Claude Code, Codex, DeepSeek Harness, or Ditto Code. Each session remember
> L33: |**Connect your own models**|Choose Ollama, LM Studio, OpenRouter, NVIDIA NIM, Gemini, DeepSeek, or a compatible cu

## 星数曲线

```mermaid
xychart-beta
    title "JayDev-27/claude-desktop-ditto 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-22", "2027-01-02"]
    y-axis "stars" 2 --> 16
    line [3, 10, 13, 14, 15, 15]
```

2026-12-12 3 → 2027-01-02 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `729c6d5ce554` · [字段定义](../../DATASET.md)*

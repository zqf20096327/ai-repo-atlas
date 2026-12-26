# JayDev-27/claude-desktop-ditto

⭐ 15 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JayDev-27/claude-desktop-ditto) · [官网](https://jaydev-27.github.io/claude-desktop-ditto/) · 个人维护

**macOS 桌面工作区：本地/自有模型聊天并在项目中运行五种编码 Agent**

基于 Tauri 2 + React + Rust 的开源 macOS 应用，把聊天与编码 Agent 会话放在一个工作区：支持 OpenCode、Claude Code、Codex、DeepSeek Harness、Ditto Code 五种 harness，可接 Ollama、LM Studio、OpenRouter、NVIDIA NIM、Gemini、DeepSeek 或自定义兼容端点；提供 diff 行级评论回传聊天、会话回溯、SSH/Codespace 远程会话与手机 Remote Control、语音听写和像素宠物。提供 Apple silicon 磁盘镜像下载，也可源码构建（需 Xcode CLI、Node.js 22.12+、Rust）；Windows 支持在开发中；首个构建未签名需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种编码 harness 可选，每个会话记住所用 harness
- 支持 Ollama、LM Studio、OpenRouter、Gemini、DeepSeek 等自有模型接入
- diff 行级评论作为 review 发送聊天，可回滚到任意消息之前
- SSH 服务器或 GitHub Codespace 上运行会话并从手机遥控

## 适用场景

- 在一个桌面应用里同时使用本地模型和多种编码 Agent
- 对自己的订阅/账号模型与本地 Ollama 模型统一管理
- 在 SSH 服务器或 Codespace 上跑 Agent 并用手机跟进
- 对 Agent 代码改动逐行评论并回传为 review

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L5: **Chat with local or hosted models, run coding agents in your projects, and review their work in one macOS app.**
> L31: |**Five coding harnesses**|Use OpenCode, Claude Code, Codex, DeepSeek Harness, or Ditto Code. Each session remember
> L33: |**Connect your own models**|Choose Ollama, LM Studio, OpenRouter, NVIDIA NIM, Gemini, DeepSeek, or a compatible cu

## 星数曲线

```mermaid
xychart-beta
    title "JayDev-27/claude-desktop-ditto 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 16
    line [3, 10, 13, 14, 15, 15]
```

2026-12-12 3 → 2026-12-26 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b9c14a861aa7` · [字段定义](../../DATASET.md)*

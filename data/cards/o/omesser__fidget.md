# omesser/fidget

⭐ 13 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/omesser/fidget) · [官网](https://omesser.github.io/fidget/) · 个人维护

**桌面宠物应用，可接入已有 AI Agent 进行对话与执行任务**

基于 Rust/Tauri 的桌面宠物程序，角色在屏幕上行走、打盹、可被戳/扔/捡起，离线状态下按内置行为权重运行，无需 AI 账号或 API key。接入已有 Agent（如 Claude Code、Codex、Cursor 或任意 ACP harness）后，宠物可进行对话、借助 Agent 记忆跨会话认识用户、并经用户授权读取窗口标题以调整话题，通过 Agent 在本机执行实际任务。提供 11 个内置角色，角色性格为纯文本文件、可自制或导入 ZIP。AI 部分可选：不接入时宠物仍可离线运行。提供 macOS（Homebrew/DMG）、Linux（AppImage/deb）、Windows 安装包，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线运行无需 API key，接入 AI 为可选功能
- 支持接入 Claude Code、Codex、Cursor 或任意 ACP harness，也可配 OpenAI-compatible 端点（含 Ollama 预设）
- 角色性格为纯文本文件，可编辑或导入 ZIP 自制角色
- 使用所接 Agent 自身的记忆实现跨会话认知

## 适用场景

- 在桌面养一只可对话互动的电子宠物
- 通过宠物角色调用已有 Agent 在本机执行任务
- 自定义角色性格与外观打造专属桌宠

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: # Fidget is a desktop pet that keeps you company, and pitches in when you ask
> L15: The AI part is optional. Without it, your pet still walks, naps, and plays. With it, your pet comes to life: it tal
> L27: - **Keeps you company:** It walks, naps, and reacts to your open windows. It works offline, with no AI account or s

## 星数曲线

```mermaid
xychart-beta
    title "omesser/fidget 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-05", "2026-12-22", "2026-12-27", "2026-12-30"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `e1776fb8b9b2` · [字段定义](../../DATASET.md)*

# Valen-Team/open-skydive

⭐ 778 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**开源跨平台桌面 AI 助手：语音/文字操控并审批每一步点击**

基于 Electron 的桌面 AI 助手，按口述或键入指令在跨应用场景中查找信息、点击按钮、填写表单。支持本地离线语音识别（英文/普通话及多语言扩展包）、本地 OCR/视觉模型与逐步点击审批（Esc 随时接管）。视觉模型可选本地运行（Ollama/LM Studio）或云端（Codex/ChatGPT 登录、API key、Gemini Live、OpenAI Realtime、Qwen Live）。提供 DMG/PKG/EXE/DEB 安装包、脚本安装器与 Homebrew，亦可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线语音识别与本地视觉模型运行（Ollama/LM Studio）
- 逐步点击审批机制，Esc 一次中断、两秒内两次退出桌面控制
- 跨平台安装包（macOS/Windows/Linux）与 shell/PowerShell 脚本安装器
- 通过零依赖 stdio MCP 服务器连接 Claude Code/Codex/Cursor/OpenCode

## 适用场景

- 用语音或文字让助手在多个应用间复制信息并填表
- 供应商报价比对并自动填写决策表单（每步人工审批）
- 无 API key 场景下用本地命令与练习画布离线体验

## 场景标签

`GUI 自动化` `AI 助手` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open Skydive is an open-source AI desktop assistant that follows spoken or typed instructions to find information, 
> L16: - **Manual control** — Approve each step or press **Esc** to stop.
> L112: - **Hosted vision.** Sign in with ChatGPT through Codex or use a provider API key. Your provider can receive selec

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 23 --> 846
    line [91, 273, 370, 418, 468, 557, 613, 670, 706, 737, 778]
```

2026-12-17 91 → 2026-12-27 778（+687）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fa5da9e517f1` · [字段定义](../../DATASET.md)*

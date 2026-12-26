# Valen-Team/open-skydive

⭐ 737 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**开源桌面 AI 助手：语音/文本指令控制桌面并逐步审批**

跨 macOS、Windows 与 Linux 的开源 AI 桌面助手，按语音或文字指令执行查找信息、点击按钮、填写表单等跨应用操作，提供逐步审批、Esc 中断与 Smart 模式自动执行已验证低风险步骤。本地能力包括离线英文/普通话语音识别、本地 OCR 视觉模型（Ollama/LM Studio），也可接入 Codex、Gemini Live、Qwen Live 等托管服务；通过 MCP server 供 Claude Code、Codex 等编码代理调用。安装提供签名 DMG/PKG、Windows EXE、Linux DEB、脚本安装器与 Homebrew。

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

- 语音或文本指令跨应用操作桌面，逐步审批 + Esc 一键接管
- 本地离线语音识别与本地视觉模型（Ollama/LM Studio）
- 零依赖 stdio MCP server，可被 Claude Code/Codex/Cursor/OpenCode 连接
- 提供 Apple silicon 签名安装包与 SHA-256 校验的脚本安装器

## 适用场景

- 用语音让助手在多个应用间复制信息、填表单
- 训练和演示场景在本地离线跑命令、不连云
- 让编码代理通过 MCP 读取桌面状态并执行操作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open Skydive is an open-source AI desktop assistant that follows spoken or typed instructions to find information, 
> L111: - **Local vision.** Run a vision model locally in Ollama or LM Studio, choose **Single**, and keep cloud features 
> L158: Connect **Claude Code**, **Codex**, **Cursor** or **OpenCode** via the zero-dependency stdio MCP server (`desktop/

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 27 --> 801
    line [91, 273, 370, 418, 468, 557, 613, 670, 706, 737]
```

2026-12-17 91 → 2026-12-26 737（+646）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `093125db48d5` · [字段定义](../../DATASET.md)*

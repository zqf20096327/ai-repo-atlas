# Valen-Team/open-skydive

⭐ 370 · JavaScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**开源跨平台桌面语音/文字操控 agent，逐击审批**

Electron 桌面应用，让用户以英语或中文语音、文字指令操控 macOS/Windows/Linux 桌面：内置本地语音识别（134 MB 语音包）与 OCR 截图理解，连接 OpenAI/DeepSeek/自定义端点的视觉模型驱动桌面操作，每次点击需用户确认，支持中途暂停、打断与指针接管。提供离线练习画布（无需 API key）、MCP 集成，macOS 构建未经公证、Windows 安装包未签名，源码运行需 Node.js 22.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音识别，支持英语与中文指令
- 每次点击需用户审批，Esc 一次中断/两次退出
- 支持 OpenAI、DeepSeek 与自定义端点视觉模型
- 提供离线一键演示与练习画布，无需 API key

## 适用场景

- 用语音或中文指令操控桌面应用与浏览器设置
- 无需 API key 体验离线桌面自动化演示
- 通过 MCP 接入 Claude Code、Codex、Cursor 等工具

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Control your desktop as you speak. Speak in English or Mandarin, or type a request. Speech recognition runs locally
> L74: 1. **Connect a model.** Choose **Connect your desktop**. Use **OpenAI** (default), **DeepSeek** or **Custom endpoin
> L96: - Connect Claude Code, Codex, Cursor or OpenCode over MCP · Testing · Performance · Build installers

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 64 --> 397
    line [91, 273, 370]
```

2026-12-17 91 → 2026-12-19 370（+279）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f437fd0ca483` · [字段定义](../../DATASET.md)*

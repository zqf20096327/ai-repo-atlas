# Valen-Team/open-skydive

⭐ 273 · JavaScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Valen-Team/open-skydive) · [官网](https://valen-team.github.io/open-skydive/) · 组织维护 · 中文 README

**语音/文字控制桌面的开源代理，逐击确认，支持中文**

跨平台桌面应用：用户用英语或普通话语音（本地 ASR）或文字下达指令，由视觉模型驱动代理操作浏览器与桌面，每次点击需用户审批，可随时打断接管。提供离线练习画布（无需 API key）、本地命令模式与 Single/Dual 两种共享模式；Dual 模式默认将截图与转录发给 Valen 校验意图。提供 DMG/EXE/DEB 安装包，macOS 构建未经公证，macOS/Windows 源码运行时桌面控制为实验性。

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

- 本地语音识别支持英语与普通话，可中途暂停或纠正目标
- 每次点击需审批，Esc 一次打断、两次退出桌面控制
- 无需 API key 的离线练习画布与本地命令模式
- 通过 MCP 连接 Claude Code、Codex、Cursor 或 OpenCode

## 适用场景

- 用普通话语音指挥浏览器和桌面完成操作
- 不想把整屏截图交给云服务，只在选定区域共享
- 无 API key 环境下离线试用桌面自动化练习

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Control your desktop as you speak. Speak in English or Mandarin, or type a request. Speech recognition runs locally
> L57: 1. **Connect a model.** Start with the default DeepSeek Vision, choose **OpenAI**, or open **Custom endpoint** for 
> L82: Open Skydive is an independent, open-source alternative to OpenAI Skydive by Valen Team. It has no affiliation with

## 星数曲线

```mermaid
xychart-beta
    title "Valen-Team/open-skydive 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 73 --> 291
    line [91, 273]
```

2026-12-17 91 → 2026-12-18 273（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8605a5d3966f` · [字段定义](../../DATASET.md)*

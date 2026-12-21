# taoeffect/dez

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/taoeffect/dez) · 个人维护

**面向创作者的纯文本 AI 多媒体工作室：在可编辑文档中对话生成图文音视频**

基于 Tauri (Rust) + Vue 3 的桌面应用（macOS/Linux），以可编辑纯文本文档为界面与 AI 对话，生成并编辑图片、视频、音乐与配音，支持脚本与小游戏等 mini-app，内置节拍匹配音乐视频制作流程。通过 Venice、OpenRouter、Kimi、GitHub Copilot 等多个服务接入模型，也可添加任意 OpenAI/Anthropic 兼容服务器作为自定义本地 provider。运行在沙箱内（macOS Seatbelt、Linux Landlock），对话历史保存在本机，可导出 Markdown。README 未提供安装命令，仅给出 Linux AppImage 与 macOS DMG 打包说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯文本文档界面：对话、编辑任意消息（含 AI 回复）、多标签会话
- 支持数百个模型生成与编辑图片、视频、音乐、配音
- 沙箱运行并隐藏系统文件路径，文件路径不发送给 provider
- 支持添加任意 OpenAI/Anthropic 兼容服务器作为自定义 provider

## 适用场景

- 在一个纯文本文档里与 AI 协作生成音乐视频
- 用 AI 制作小游戏和视频特效 mini-app
- 在本地接入自有模型服务进行多媒体创作

## 场景标签

`图像生成` `视频生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Talk with AI in a fully editable plaintext document.
> L13: - 🎨 Create and edit images, video, music, and voice overs with hundreds of models
> L16: - 🔒 Sandboxed: Dez won't harm your computer. (Seatbelt on macOS, Landlock on Linux)

## 星数曲线

```mermaid
xychart-beta
    title "taoeffect/dez 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-21"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-16 12 → 2026-12-21 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5c1a845a1aa2` · [字段定义](../../DATASET.md)*

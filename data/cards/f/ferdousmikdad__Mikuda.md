# ferdousmikdad/Mikuda

⭐ 53 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ferdousmikdad/Mikuda) · [官网](https://mikuda.ferdousmikdad.com/) · 个人维护

**Windows 桌面语音助手：说一句话替你点击打字**

MIT 协议、Rust 编写的桌面语音助手与 computer-use agent：按住 Ctrl+Space 说话、唤醒词或输入文字，本地 Whisper 转写，简单命令（计算器、压缩、定时）不经 AI 直接执行，复杂任务交给所选云端或本地模型，通过读取屏幕与操控鼠标键盘完成任务，无需逐应用插件。提供确认危险步骤、碰鼠标暂停、双击 Esc 停止等安全机制；私人模式可屏蔽全部云服务。Windows 提供安装包，macOS 处于早期，Linux 仅可自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音本地转写（Whisper），支持英语与孟加拉语的离线日常命令
- 通过屏幕读取与鼠标键盘操控执行任务，无需逐应用插件
- 可接入 Claude/Codex/Gemini/本地模型，或完全不使用 AI
- mikuda mcp 作为 MCP 服务器，供 Claude Code 等助手访问屏幕

## 适用场景

- 一句话让电脑代为操作：找视频、填表格、开应用
- 本地模型或私人模式下不让请求离开本机
- 通过 MCP 让其他 AI 助手借用屏幕操作能力

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Mikuda is a voice assistant that uses your computer for you.** Say it or type it, and this AI agent clicks and typ
> L23: 3. **It does it.** It looks at the screen and uses the mouse and keyboard, as you would. No plugin is needed for ea
> L66: **What is Mikuda?** A free, open-source desktop voice assistant and computer-use agent for Windows. It does tasks i

## 星数曲线

```mermaid
xychart-beta
    title "ferdousmikdad/Mikuda 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 27 --> 55
    line [29, 53]
```

2026-12-20 29 → 2026-12-21 53（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dff41c581470` · [字段定义](../../DATASET.md)*

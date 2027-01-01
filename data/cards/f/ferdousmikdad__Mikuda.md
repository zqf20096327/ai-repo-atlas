# ferdousmikdad/Mikuda

⭐ 74 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ferdousmikdad/Mikuda) · [官网](https://mikuda.ferdousmikdad.com/) · 个人维护

**开源 Windows 语音桌面助手：替你点击和输入的计算机操作 agent**

Mikuda 是面向 Windows 10/11 的免费开源桌面语音助手与 computer-use agent，以 Rust 编写、MIT 许可。工作流程四步：Ctrl+Space 或唤醒词语音输入（本地 Whisper 转文字）、简单命令无需 AI 直接处理（支持英语与孟加拉语）、按屏幕观察并用鼠标键盘执行操作、口头与文字汇报结果。AI 后端可选 Claude、Codex（ChatGPT 套餐）、Gemini 或本地模型，支持私有模式阻断全部云服务，并提供四类安全控制（触碰鼠标暂停、风险步骤确认、双击 Esc 停止、语音撤销）。当前为 beta，Mac 支持较早，Linux（X11）非常早期，Wayland 尚无法读取屏幕。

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

- 语音输入经本地 Whisper 在本机转文字，简单命令不调用 AI（英语与孟加拉语）
- 观察屏幕并以鼠标键盘操作任意应用，无需逐应用插件
- AI 后端可选：Claude（经 Claude Code）、Codex、Gemini、本地模型或无 AI
- `mikuda mcp` 提供 MCP 服务器，其他 AI 助手可经其操作屏幕

## 适用场景

- 用一句话让电脑在已有应用中执行任务（如搜视频并填入表格）
- 在孟加拉语场景下进行本地语音控制
- 通过本地模型或私有模式实现不外发的日常命令
- 让 Claude Code 等助手经 MCP 查看并使用屏幕

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Mikuda is a voice assistant that uses your computer for you.** Say it or type it, and this AI agent clicks and typ
> L23: 3. **It does it.** It looks at the screen and uses the mouse and keyboard, as you would. No plugin is needed for ea
> L66: **What is Mikuda?** A free, open-source desktop voice assistant and computer-use agent for Windows. It does tasks i

## 星数曲线

```mermaid
xychart-beta
    title "ferdousmikdad/Mikuda 星数(近 10 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 25 --> 78
    line [29, 53, 60, 65, 67, 69, 70, 71, 73, 74]
```

2026-12-20 29 → 2027-01-01 74（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `87689e2303e3` · [字段定义](../../DATASET.md)*

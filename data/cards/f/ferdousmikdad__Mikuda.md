# ferdousmikdad/Mikuda

⭐ 74 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ferdousmikdad/Mikuda) · [官网](https://mikuda.ferdousmikdad.com/) · 个人维护 · 中文 README

**Windows 桌面语音助手：说话即代替你点击和输入操作电脑**

Rust 编写的开源桌面语音助手与 computer-use agent，MIT 许可。用户按 Ctrl+Space 或说唤醒词下达任务，日常命令本地处理无需 AI，复杂任务交给所选模型（Claude、Codex、Gemini、本地模型），由其读取屏幕文本/图片并用鼠标键盘操作既有应用，无需逐应用插件。语音转文字由 Whisper 在本地完成，Bangla 可选 Sarvam 云服务。提供私密模式、风险步骤确认、双击 Esc 停止等安全机制；自称 beta，Linux Wayland 下尚不能看到屏幕。可经 mikuda mcp 作为 MCP 服务器供其他助手使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音或文字驱动屏幕操作，日常命令本地匹配、无需 AI（支持英文与 Bangla）
- Whisper 本地语音转文字，私密模式阻断全部云服务
- 可选 Claude、Codex、Gemini 或本地模型，Claude Code 测试最多
- mikuda mcp 提供 MCP 服务器，供 Claude Code 等助手操作屏幕

## 适用场景

- 语音让电脑自动在既有应用中完成多步任务
- 本地/离线处理日常命令与语音输入
- 让 Claude Code 等助手通过 MCP 查看和操作屏幕

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Mikuda is a voice assistant that uses your computer for you.** Say it or type it, and this AI agent clicks and typ
> L23: 3. **It does it.** It looks at the screen and uses the mouse and keyboard, as you would. No plugin is needed for ea
> L66: **What is Mikuda?** A free, open-source desktop voice assistant and computer-use agent for Windows. It does tasks i

## 星数曲线

```mermaid
xychart-beta
    title "ferdousmikdad/Mikuda 星数(近 11 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 78
    line [29, 53, 60, 65, 67, 69, 70, 71, 73, 74, 74]
```

2026-12-20 29 → 2027-01-02 74（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d7c6d41cbf8a` · [字段定义](../../DATASET.md)*

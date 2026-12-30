# leopiney/wolfbud

⭐ 15 · Vue · MIT · 推送 2026-12-10 · [GitHub](https://github.com/leopiney/wolfbud) · 个人维护

**macOS 菜单栏应用：全局快捷键语音转文字与文字转语音**

基于 Tauri（Rust + Node.js）构建的 macOS 菜单栏应用，通过用户自备的 ElevenLabs API key 调用 Scribe v3 Live 模型实现全局语音转文字，转写文本直接粘贴到当前应用；说话时的关键术语会内联高亮并收集为 chips 存入历史。另支持调用 ElevenLabs 语音与 Eleven v4 Turbo 模型朗读剪贴板文本。提供悬浮实时转写窗口、录音时自动压低系统音量。安装走 Releases 页 .dmg，或本地用 Rust/Node/pnpm 构建；须授予辅助功能与麦克风权限。README 声明与 ElevenLabs 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ⌘⇧Space 全局快捷键录音，转写结果直接粘贴到当前应用
- 说话时关键术语内联高亮并收集为 chips 保存到历史
- 调用 ElevenLabs Scribe v3 Live 与 Eleven v4 Turbo 模型，需自备 API key
- 悬浮窗实时转写，录音时自动压低系统音量

## 适用场景

- 在 Mac 任意应用中按快捷键口述输入文字
- 把剪贴板里的文本朗读出来
- 口述时自动记录人名、文件名等关键术语

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: Wolfbud is a macOS menubar app that gives you **speech-to-text** and **text-to-speech** from anywhere on your Mac. I
> L9: - **Speech-to-Text** — Press **⌘ Shift Space** to start recording, speak, then press **⌘ Shift Space** again to stop
> L17: - Requires an ElevenLabs API key

## 星数曲线

```mermaid
xychart-beta
    title "leopiney/wolfbud 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `556f8868a69e` · [字段定义](../../DATASET.md)*

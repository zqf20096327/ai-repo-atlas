# AyushPandey218/swift-speak

⭐ 36 · Rust · MIT · 推送 2026-12-10 · [GitHub](https://github.com/AyushPandey218/swift-speak) · 个人维护

**Windows 本地离线语音听写应用，按键说话即转文字**

基于 Tauri 2（Rust + React）的 Windows 听写工具：按住全局热键（默认 F8）说话，松开后由内置的 whisper.cpp 与 Whisper base 模型在本地 CPU 上转录，文字逐键输入当前窗口或复制到剪贴板。音频不离开本机，安装包内置引擎与模型无需额外下载。支持 5 种识别语言、麦克风选择与增益调节、9 种悬浮窗位置、开机自启与托盘驻留；AI Quick-Send 可在输入后自动回车发送到聊天框。开发运行需 Node.js 20+、Rust、Tauri 前置条件与 Git LFS。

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

- 按住热键说话、松开即转文字输入任意应用
- whisper.cpp + base 模型完全离线转录，音频不上传
- 全局热键 + 悬浮状态窗 + 托盘常驻，9 种位置可选
- 支持英/印地/西/法/德语识别与麦克风增益调节

## 适用场景

- 在任意 Windows 应用中用语音代替键盘输入
- 不联网环境下进行私密语音听写
- 口语化的提示词快速发送到 AI 聊天框

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L10:  Hold a hotkey in any app, speak, let go — and Swift Speak types what you said, transcribed on your own PC.
> L29:  Speech is turned into text by whisper.cpp with the Whisper <code>base</code> model, running on your own CPU. No au

## 星数曲线

```mermaid
xychart-beta
    title "AyushPandey218/swift-speak 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-20", "2026-12-26"]
    y-axis "stars" 32 --> 37
    line [33, 35, 36, 36]
```

2026-12-03 33 → 2026-12-26 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `96915cacedb9` · [字段定义](../../DATASET.md)*

# leohearts/fcitx5-agy-voice

⭐ 20 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/leohearts/fcitx5-agy-voice) · 个人维护

**Linux/Windows/macOS 系统级语音输入工具，复用 Antigravity 语音转写**

通过原生 Fcitx5 插件与托盘客户端，将 Antigravity 的语音输入扩展到系统任意应用：按热键录音后经本地 Antigravity language_server 做流式转写，未运行 Antigravity 时可配置 Gemini Cloud API 兜底。转写时附带光标周边文本、活动窗口无障碍上下文与自定义 phrases.txt，以提升中英混排与技术名词的识别。支持 KDE/Hyprland/GNOME 等 Wayland 桌面的跟随光标悬浮条，自动匹配系统语言；macOS 客户端为实验性且未经实机测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 ~/.gemini/antigravity/daemon/*.json 自动发现本地 Antigravity 守护进程，无需手动配置端口与 token
- 读取周边文本、窗口上下文（AT-SPI2/Win32/AXUIElement）与自定义词表参与转写
- KDE/Hyprland/GNOME 等 Wayland 桌面下的跟随光标悬浮条，非抢焦点设计
- 支持 en/zh/es/ja/ru 语言自动匹配与设置覆盖

## 适用场景

- 在 Linux 任意应用的输入框里按 Ctrl+Alt+M 用语音输入文字
- 中英混排的技术写作场景下做语音听写
- 不运行 Antigravity 时改用自己的 Gemini API key 作为转写后端

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: Antigravity's built-in voice input is by far the most accurate speech-to-text I've used—mostly because it feeds sur
> L19: - Optional Gemini Cloud API fallback if Antigravity isn't running
> L142: - **Shared streaming engine (`voice_engine.py`, `daemon_discovery.py`, `audio_capture.py`)**: When you hit the hot

## 星数曲线

```mermaid
xychart-beta
    title "leohearts/fcitx5-agy-voice 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-31 20 → 2027-01-01 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c4a44d75120e` · [字段定义](../../DATASET.md)*

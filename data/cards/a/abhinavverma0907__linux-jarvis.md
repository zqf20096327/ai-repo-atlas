# abhinavverma0907/linux-jarvis

⭐ 4 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/abhinavverma0907/linux-jarvis) · 个人维护

**Linux Hyprland 桌面的语音助手：唤醒后用语音控制桌面**

面向 Hyprland/Wayland 桌面的个人开源语音助手：openWakeWord 检测 "hey Jarvis" 唤醒词，Whisper 本地做语音识别，Kokoro（或 Piper）本地合成语音回答。思考层默认走 Claude Code 登录（无需 API key），或切换到 OpenAI 风格 API 的本地/托管模型。提供三级分流：简单指令不经 AI 直接执行、快问走常驻小模型、工具任务走默认模型。可通过 desktop_mcp.py 指向屏幕元素并在确认后控制鼠标键盘；含敏感信息拒绝规则与操作日志。仅作者本人笔记本上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- openWakeWord+Whisper+Kokoro 全本地语音链路，音频不出机器
- 三级模型分流：即时指令、常驻快模型、带工具的默认模型
- 屏幕指点（画圈标注）与经确认的鼠标键盘控制（ydotool）
- 敏感内容硬拒绝规则、操作确认与 actions.log 审计日志

## 适用场景

- 在 Hyprland 桌面上用语音问问题、调音量、开应用
- 让助手找到并指出屏幕上的按钮，或代为点击输入
- 用本地 Ollama 模型保持对话内容不出本机

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A voice assistant for my Hyprland desktop, made by Abhinav Verma.
> L15: Speech recognition and the voice run locally. For the thinking you choose:
> L34: mic → openWakeWord → Whisper → instant command | fast model | smart model + tools → Kokoro → speaker

## 星数曲线

```mermaid
xychart-beta
    title "abhinavverma0907/linux-jarvis 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b1a72e230a39` · [字段定义](../../DATASET.md)*

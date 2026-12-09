# davytheprogrammer/interview-agent

⭐ 4 · Rust · MIT · 推送 2026-12-02 · [GitHub](https://github.com/davytheprogrammer/interview-agent) · [官网](https://github.com/davytheprogrammer/interview-agent/releases/latest) · 个人维护

**为面试与会议场景提供实时转录与浮窗提示的桌面 AI 助手**

基于 Tauri 2、Rust、React 构建的桌面应用（应用名 Live Companion），面向 Windows 与 Linux，提供三种模式：会议模式将计算机输出音频经 Meta Muse 转录后生成会话建议，编码模式接受输入问题或麦克风语音生成代码解释与调试建议，截图模式分析屏幕捕获内容并支持追问。用户需自备各服务商 API key，密钥经操作系统凭据库存储；转录环节需 Meta Muse key，当前依赖网络与外部服务，无离线路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种输入模式：会议音频转录、编码问答、截图分析
- 支持 Gemini、Together AI、Rax AI、Meta Muse、NVIDIA 多个服务商并可在配置间回退
- 置顶浮窗 teleprompter，支持透明度调节与多种布局
- Windows WASAPI 与 Linux PulseAudio/PipeWire 音频捕获

## 适用场景

- 面试或会议期间实时获取针对提问的建议
- 对代码问题请求解释与调试帮助
- 截图让 AI 解释代码、题目或图表

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7: **Interview Agent** is an open-source AI interview assistant with real-time transcription, coding help, and screensh
> L21: - **Multiple AI providers:** choose Gemini, Together AI, Rax AI, Meta Muse, or NVIDIA in Settings and test a connec
> L58: |Meta Muse|Muse Spark for text and screenshot analysis; Muse Voice Transcribe for live speech|

## 星数曲线

```mermaid
xychart-beta
    title "davytheprogrammer/interview-agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f6429ceb5ceb` · [字段定义](../../DATASET.md)*

# carbongotfound/altitude

⭐ 65 · Swift · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/carbongotfound/altitude) · 个人维护

**macOS 本地优先的屏幕操作助手：看屏、点击、代你操作**

原生 SwiftUI macOS 应用，按 ⌥Space 后接收语音或文字指令，截取屏幕、移动光标、点击、键入并在应用上绘制箭头与清单，可完成填表、回邮件、整理窗口等任务。模型侧支持 Claude Code CLI（默认）、Codex CLI、Ollama/LM Studio/llama.cpp/MLX 本地运行时及各类 API。语音识别用本机 Whisper，语音回复用本机 Kokoro。要求 macOS 14+，提供 dmg 安装包与源码构建路径，会话不落盘、无历史记录，仅保留用户声明的偏好。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕感知与光标/键盘自动化操作，支持绘制标注与窗口排布
- 多模型接入：Claude Code/Codex CLI、Ollama/LM Studio/llama.cpp/MLX、OpenAI 兼容 API
- Whisper 语音识别与 Kokoro 语音回复均在本地 Mac 运行
- 无会话历史，屏幕内容不写入磁盘，密码字段不代输

## 适用场景

- 用语音或文字让助手代为填写报销单等表单
- 自然语言查找系统设置并获得箭头引导而非代点
- 让助手持续监控页面直到目标状态出现

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Altitude is an open-source, local-first computer-use assistant for macOS. Press **⌥Space**, say or type what you
> L19: It works with any model:
> L21: - **Local:** Ollama, LM Studio, llama.cpp or MLX.

## 星数曲线

```mermaid
xychart-beta
    title "carbongotfound/altitude 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 71
    line [3, 65]
```

2026-12-17 3 → 2026-12-18 65（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `801166139954` · [字段定义](../../DATASET.md)*

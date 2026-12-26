# marlon-agents/voice-ai-agent

⭐ 6 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/marlon-agents/voice-ai-agent) · 个人维护

**Windows 桌面语音 AI 助手：语音控制应用与多步自动化**

基于 Python 的 Windows 桌面悬浮语音助手，以可拖动的悬浮球形式运行，带 60 FPS 语音均衡器动画。启动时预索引全部已安装应用，直接启动指令不经 LLM、解析耗时低于 3ms；复杂任务由多步 Agent 执行（如打开 Word 写作、搜索并播放 YouTube 音乐、管理文件夹、控制音量）。语音输出用 edge-tts 神经 TTS，输入经 VAD 静音检测支持对话轮转。支持通过官方 CLI 接入 Gemini/Claude/Codex 订阅（无需 API 计费），也可接入本地 Ollama 或 API key。安装走 git clone 加 Windows 一键安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预映射应用索引，启动指令 <3ms 直达、不等待 LLM
- 通过官方 CLI 使用 Gemini/Claude/Codex 订阅，无需 API 计费
- 多步桌面自动化链（open_app→prepare_editor→type_text）
- 悬浮球交互：拖动移动、短按说话、右键设置

## 适用场景

- 用语音直接启动应用、搜索网页、开关文件夹
- 口述让 AI 打开 Word 并代写文本
- 语音控制音乐播放与系统音量

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Autonomous Floating Voice AI Desktop Assistant for Windows**
> L18:  Automatically scans and indexes **all installed Windows applications** (Start Menu shortcuts, Desktop shortcuts, M
> L87: |**Gemini CLI** (`@google/gemini-cli`)|Official Google Account OAuth|Uses your Google / Gemini subscription|

## 星数曲线

```mermaid
xychart-beta
    title "marlon-agents/voice-ai-agent 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-23", "2026-12-26"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-13 4 → 2026-12-26 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `aaff799f4f1b` · [字段定义](../../DATASET.md)*

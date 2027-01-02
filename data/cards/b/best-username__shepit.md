# best-username/shepit

⭐ 9 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/best-username/shepit) · 个人维护

**macOS 本地会议录音转写工具：录音不上云、无会议机器人**

检测 Zoom、Meet、Teams、Slack、Telegram 等通话应用占用麦克风后自动录制双方音频（含耳机端），经 LocalVQE 回声消除后在本地用 Whisper large-v3 转写，可按词汇表修正人名术语并生成 summary.md，每通电话存为 ~/Calls 下的 audio/transcript/summary 文件。摘要由已安装的 Claude Code 或 Codex 撰写，也可接任意 OpenAI 兼容 API（含本地模型）。需 macOS 15+ Apple Silicon，经 git clone 安装脚本部署，无云端记录器与订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper 本地转写，音频不出 Mac；无摘要模式下无任何数据外发
- 通话应用占用麦克风时自动开始/停止录制，支持菜单栏与终端 CLI
- 支持按声音区分说话人（sherpa-onnx）、多语言自动检测与词汇表修正
- 摘要写作器可选 Claude Code、Codex 或任意 OpenAI 兼容 API（含 Ollama/LM Studio 本地）

## 适用场景

- 在 Zoom/Teams 等会议中留存双方通话的本地转写与纪要
- 不希望会议机器人入会或使用云端录音的场景
- 需要按词汇表修正人名、术语并按时间戳回听重点片段

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L13: *Shepit* ("whisper" in Ukrainian) notices a call in Zoom, Meet, Teams, Slack or Telegram and records
> L14: both sides: your microphone and the call audio, headphones included. Whisper transcribes it on the
> L15: Mac. The summary is written by the Claude Code or Codex you already have (or any OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "best-username/shepit 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 8, 9, 9]
```

2026-12-14 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `858f88d9827f` · [字段定义](../../DATASET.md)*

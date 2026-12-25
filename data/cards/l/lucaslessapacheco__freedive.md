# lucaslessapacheco/freedive

⭐ 3 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/lucaslessapacheco/freedive) · [官网](https://freedive.run) · 个人维护

**给 Windows/Linux 用户的语音与屏幕自动化 agent，用订阅计划免 API key**

FreeDive 是面向 Windows 10/11 与 Linux（beta）的语音与屏幕 agent：按 Ctrl+Space 说或输入请求，它读取屏幕、规划步骤并执行（单应用内或全屏幕模式）。运行依赖已登录的 Codex CLI 或 Claude Code CLI，复用用户已付费的 ChatGPT 或 Claude 订阅，无需 API key；语音转文字在本机完成（Parakeet v3 或 Whisper small）。关键机制包括发送前 4 秒审查暂停、隐私遮罩（遮盖证件号/卡号/余额）、即时本地命令与可录制的 Routines。限制：Linux 为 beta，Wayland 下部分功能受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用 ChatGPT/Claude 订阅计划运行，无需 API key
- 本机语音识别（Parakeet v3/Whisper small），语音不上传
- 隐私遮罩在本地遮盖 CPF/CNPJ、卡号与余额后再送 AI
- 发送/删除前 4 秒审查暂停，Esc 两次全停

## 适用场景

- 语音口述让 agent 代为操作桌面应用和浏览器
- 给无 API 的旧系统填表、按人的方式操作界面
- 给不熟悉鼠标的人做 Guide 模式教学演示

## 场景标签

`GUI 自动化` `语音 Agent` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L21: FreeDive is a voice and screen agent for Windows 10 and 11, and for Linux (beta). Press **Ctrl+Space**, say or type
> L24: clicks. It runs on **the ChatGPT or Claude plan you already pay for**, through the Codex or Claude
> L109: **First run.** FreeDive looks for a signed-in Codex CLI (your ChatGPT plan), then Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "lucaslessapacheco/freedive 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ae77d3a7576d` · [字段定义](../../DATASET.md)*

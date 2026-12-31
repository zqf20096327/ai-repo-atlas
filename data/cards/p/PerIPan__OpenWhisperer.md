# PerIPan/OpenWhisperer

⭐ 10 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/PerIPan/OpenWhisperer) · [官网](https://www.openwhisperer.com) · 个人维护

**给 Mac 上的 AI 编码 CLI 加上本地语音输入与朗读的语音层**

面向 Apple Silicon Mac 的语音交互应用，为 Claude Code、Codex CLI、Antigravity、Pi 等编码代理提供语音模式：本地 Whisper STT 转写语音输入并键入目标应用，AI 回复经本地 TTS 朗读，支持 Hold-to-Talk、Press-to-Talk、Hands-Free 三种输入模式，另提供六种语音角色、多语言回复、翻译模型、自绘悬浮窗与设置界面。全部推理在本机运行，不调用云端 API；需授予麦克风与辅助功能权限。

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

- 本地 STT 与 TTS 全程离线，语音数据不出本机
- 三种语音输入模式，含免提的静音自动转写与语音打断
- 与多个编码代理 CLI 的逐个连接配置与角色设定
- 提供 HTTP 状态/事件接口与 MCP 端点供同机程序集成

## 适用场景

- 我想用说话方式向编码 CLI 下达指令并听它读出回复
- 双手忙别的时用免提模式与编码代理对话
- 不想把语音数据发给云端 API 的 Mac 用户

## 场景标签

`语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: Full interactive Voice mode for Claude Code, Codex CLI, Antigravity, and Pi on Apple Silicon. Talk to your AI, hear 
> L22: You use your coding agent — **Claude Code, Codex, Antigravity, or Pi** — normally. After a turn you dictated by voi
> L24: Everything runs on your Mac — no cloud APIs; nothing you say or type leaves your machine. The only network traffic 

## 星数曲线

```mermaid
xychart-beta
    title "PerIPan/OpenWhisperer 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2026-12-31 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `63085006e6bc` · [字段定义](../../DATASET.md)*

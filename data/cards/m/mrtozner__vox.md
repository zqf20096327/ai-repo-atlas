# mrtozner/vox

⭐ 58 · Rust · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/mrtozner/vox) · 个人维护

**本地离线语音 AI 运行时：说话人识别+打断式语音对话**

以 CLI 与 Rust 库形式提供的语音运行时，单二进制运行，内置 VAD、语音转文字、说话人识别、语音合成与全双工语音对话；文本生成默认连接 Ollama，也支持任何实现 OpenAI chat 协议的本地服务。`--offline` 拒绝远程 LLM 主机与模型下载，`/v1/privacy/ledger` 可查看服务进程的出站连接。说话人声纹与长期记忆均需明确同意，可随删除说话人而清除。提供内嵌浏览器 UI、HTTP/WebSocket API 与校验过的发布产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live Talk 全双语音对话，任意阶段可打断（barge-in）
- 说话人识别与按人长期记忆，均基于同意机制，存于本地 SQLite
- --offline 模式与隐私台账端点 /v1/privacy/ledger
- OpenAI 兼容的 /v1/audio/* 与 /v1/models 端点，OpenAI SDK 可直接接入

## 适用场景

- 树莓派或本地机器上运行无云依赖的语音助手
- 需要说话人识别与跨会话记忆的离线对话设备
- 给 OpenAI SDK 用户提供本地转写与语音合成服务

## 场景标签

`语音 Agent` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: Vox is a voice AI runtime available as a CLI and a Rust library. It provides voice activity detection, speech-to-tex
> L22: - **Local voice runtime.** `vox serve` runs speech models in-process and serves the embedded browser UI. For text g
> L36: - **Speech-to-Text** &mdash; Whisper (including multilingual and large-v3-turbo models), Distil-Whisper, Sherpa-ONN

## 星数曲线

```mermaid
xychart-beta
    title "mrtozner/vox 星数(近 9 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-27", "2026-11-30"]
    y-axis "stars" 48 --> 59
    line [49, 50, 51, 49, 53, 55, 57, 58, 58]
```

2026-10-28 49 → 2026-11-30 58（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `26926ec61e39` · [字段定义](../../DATASET.md)*

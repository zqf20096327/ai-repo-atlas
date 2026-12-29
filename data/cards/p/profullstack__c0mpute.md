# profullstack/c0mpute

⭐ 15 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/profullstack/c0mpute) · [官网](https://c0mpute.com) · 组织维护

**去中心化算力网络：一条命令跑节点，贡献 CPU/GPU 做 AI 推理与转码**

CLI 优先的去中心化算力网络，节点一条脚本命令即可加入，对外提供五类任务：FFmpeg 转码、TTS/STT 语音推理、CoinPay 支付结算（DID+托管）、AI 推理（Infernet）以及存储/Git 托管。节点自动按硬件规格拉取并运行 house models，GPU 节点自动安装官方 Ollama，CPU 节点运行 llama.cpp server；发行二进制经 minisign 签名校验。付费需求目前少且不稳定，存储收益尚未开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 一条 curl 脚本安装 worker，二进制经 minisign 签名验证，支持自我更新
- GPU 节点自动部署 Ollama（捆绑 CUDA/ROCm 运行时），CPU 节点自动运行 llama.cpp 服务器
- 语音推理：Kokoro/Piper/Pocket TTS 与 faster-whisper STT，CPU int8 运行
- CoinPay 支持 16 种币或 PayPal 结算，节点可通过推荐链接邀请他人

## 适用场景

- 把闲置的家用服务器/工作站加入算力网络赚取收益
- 为应用接入去中心化的 LLM 聊天、TTS、STT 端点
- 用网络托管的加密 Git 仓库做代码托管与 push 部署

## 场景标签

`语音合成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L3: > Decentralized compute network. CLI-first. Five modules out of the box:
> L146: Every capable worker answers `infernet.inference` (chat) with no setup. If an
> L152:  dedicated VRAM; integrated APUs do not count) get the official Ollama Linux

## 星数曲线

```mermaid
xychart-beta
    title "profullstack/c0mpute 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-11-30 14 → 2026-12-29 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f7df2ea8391a` · [字段定义](../../DATASET.md)*

# jaswanthsanjay88/Bit

⭐ 25 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jaswanthsanjay88/Bit) · [官网](https://bit.jaswanthsanjay.me) · 个人维护

**隐私优先的 Android 本地 AI Agent 客户端**

运行在 Android 手机上的离线 AI Agent 应用：可在设备端运行 GGUF、BitNet、Stable Diffusion 与语音模型，也可用自带 API key 接入云模型。核心机制包括 GBNF 约束解码的多轮工具调用、四级工具审批权限、PRoot Linux 工作区（可写并运行代码）、端侧加密记忆与 RAG 文档包，以及可禁用全部出站流量的离线开关。提供 Google Play 安装包与源码构建（需 JDK 17、Android SDK/NDK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端运行 GGUF/VLM、BitNet 1-bit、Stable Diffusion 与离线语音识别/合成
- GBNF 约束解码工具调用与四级工具审批权限（含生物识别门控）
- PRoot Ubuntu/Alpine Linux 工作区，通过 PTY 终端运行命令
- 离线模式禁用全部出站网络，端侧 Keystore 加密存储

## 适用场景

- 在手机上离线运行本地大模型完成任务
- 用自带 API key 的云模型并保留端侧加密记忆
- 在手机的 Linux 工作区里让 Agent 写并运行代码
- 对网络出站敏感的隐私场景下使用 AI 助手

## 场景标签

`AI 助手` `图像生成` `RAG` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: BIT is an agent that lives on your phone. Give it a task and it works through it step by step. Run models right on y
> L30: Modern Android AI apps force a trade-off between cloud-only apps that upload every prompt and local model wrappers 
> L35: - Run quantized GGUF text models and vision-language models (with `mmproj` CLIP projectors) via JNI bindings to `ll

## 星数曲线

```mermaid
xychart-beta
    title "jaswanthsanjay88/Bit 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-06", "2026-12-19"]
    y-axis "stars" 22 --> 26
    line [24, 23, 24, 25, 25]
```

2026-11-20 24 → 2026-12-19 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8faad4e749e0` · [字段定义](../../DATASET.md)*

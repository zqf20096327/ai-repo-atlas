# blorpleapp/blorple

⭐ 66 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 组织维护

**离线优先的 Android 本地 LLM 聊天应用与本地模型运行器**

面向 Android 用户的本地优先离线 AI 聊天应用：通过 llama.cpp 在设备上运行量化 GGUF 模型、运行 LiteRT-LM 捆绑包，或连接 Ollama、LM Studio、vLLM 及 OpenAI 兼容服务器。功能覆盖 PDF/文档问答与来源引用、59 语言离线翻译、语音听写与转录、Stable Diffusion 文生图、MCP 工具服务器接入、SKILL.md 技能导入，并内置本地 OpenAI 兼容 API 服务器与 Termux 云编码 Agent 桥接。无账号、无订阅、无广告，数据留在应用沙箱。安装方式为 GitHub Release 下载 APK，需 Android 7.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp GGUF 与 LiteRT-LM 模型在设备端推理，含 RAM 适配性检查与安全回退
- 本地 PDF/文档混合检索（BM25+向量）并给出处引用，59 语言离线 ML Kit 翻译
- MCP 工具服务器接入与本地 OpenAI 兼容 API 服务器（/v1 端点、SSE）
- Strict Offline Mode 单开关阻断所有非 loopback 流量，网络策略网关带审计日志

## 适用场景

- 在手机上离线运行 GGUF 模型进行私密对话
- 基于本地 PDF/文档做带引用的问答检索
- 连接局域网内自建的 Ollama/LM Studio/vLLM 服务器
- 通过 MCP 工具服务器扩展手机上的工具调用能力

## 场景标签

`图像生成` `文档问答` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L33: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L35: `.gguf` models on-device with `llama.cpp` or `.litertlm` bundles with LiteRT-LM,
> L36: chat with local PDFs, translate 59 languages offline, or connect to Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 69
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 57, 59, 61, 62, 63, 62, 64, 66, 66]
```

2026-12-03 36 → 2027-01-02 66（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `67d1226dfd10` · [字段定义](../../DATASET.md)*

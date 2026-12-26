# blorpleapp/blorple

⭐ 62 · Dart · MIT · 推送 2026-12-25 · [GitHub](https://github.com/blorpleapp/blorple) · [官网](https://www.blorple.app) · 个人维护

**Android 离线本地 LLM 聊天应用：手机上运行 GGUF 模型**

面向 Android 的本地优先 AI 聊天应用与本地 LLM 运行器：通过 llama.cpp 在手机上运行量化 GGUF 模型、通过 LiteRT-LM 运行 .litertlm 包，也可连接 Ollama、LM Studio、vLLM 等自控的 OpenAI 兼容服务器。功能覆盖 PDF 文档问答（带来源引用）、59 种语言离线翻译、语音转写、Stable Diffusion 文生图、MCP 工具服务器、SKILL.md 技能导入等。提供 Strict Offline 模式阻断非回环流量；无账号、无广告、无分析 SDK，回滚测试会阻止分析 SDK 进入构建。以 APK 分发，需 Android 7.0+，MIT 许可。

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

- llama.cpp 在设备端运行 GGUF 模型，LiteRT-LM 运行 .litertlm 包
- 文档问答支持 BM25+向量混合检索与来源引用
- Strict Offline 模式阻断所有非回环流量，网络连接经统一策略网关与审计日志
- 内置本地 OpenAI 兼容服务器（/v1/models、/v1/chat/completions、/v1/embeddings）

## 适用场景

- 在手机上离线运行本地 LLM 聊天
- 对本地 PDF/文档做带出处的问答
- 通过 MCP 服务器扩展手机上的工具能力
- 在局域网内连接自建的 Ollama/vLLM 服务

## 场景标签

`图像生成` `文档问答` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L33: Blorple is a private, local-first offline AI chat app and local LLM runner for
> L35: `.gguf` models on-device with `llama.cpp` or `.litertlm` bundles with LiteRT-LM,
> L212: verify it against `SHA256SUMS.txt`. Requires Android 7.0 (API 24) or newer.

## 星数曲线

```mermaid
xychart-beta
    title "blorpleapp/blorple 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 34 --> 64
    line [36, 40, 42, 43, 44, 48, 49, 51, 52, 53, 54, 55, 57, 59, 61, 62]
```

2026-12-03 36 → 2026-12-26 62（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0902cd8e607e` · [字段定义](../../DATASET.md)*

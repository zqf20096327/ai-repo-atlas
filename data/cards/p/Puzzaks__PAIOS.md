# Puzzaks/PAIOS

⭐ 181 · Dart · Unlicense · 推送 2026-12-31 · [GitHub](https://github.com/Puzzaks/PAIOS) · [官网](https://puzzak.page) · 个人维护 · 中文 README

**Android 离线 AI 助手：本地运行 Gemini Nano 与 GGUF 模型**

基于 Flutter 的 Android 端 100% 离线 AI 助手，默认经 Android AICore 运行 Gemini Nano，也可一键切换到本地 llama.cpp GGUF 引擎运行开源权重模型。提供系统级数字助理、悬浮聊天气泡、图像附件、M3x Mesh 工具链、Remote MCP 接入，以及 OpenAI 兼容的局域网 API 与离线 Web UI。GPU（Vulkan）与实验性 Pixel NPU 加速可选；Gemini Nano 后端要求 Android 14+、8GB 内存及锁定 bootloader。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Unlicense |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎：Android AICore（Gemini Nano）与本地 GGUF（llama.cpp）
- 支持 CPU、可选 Vulkan GPU 层卸载与实验性 Pixel Tensor G6 NPU
- OpenAI 兼容局域网 API（:11435）与离线 Flutter Web UI
- 支持 GBNF 语法、KV cache 量化与 65,536 token 上下文

## 适用场景

- 在无网络环境下在手机上运行本地大模型对话
- 把 PAIOS 设为系统数字助理并跨应用悬浮对话
- 将手机作为局域网内的 OpenAI 兼容推理服务
- 通过 Remote MCP 扩展连接远程工具服务

## 场景标签

`AI 助手` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3:  A 100% offline, private, and powerful on-device AI assistant for Android
> L31: PAIOS puts fast, private, **100% offline AI** in your pocket — with zero mandatory accounts or cloud lock-in. Run *
> L36:  - **Local GGUF Engine (`llama.cpp`)**: Run **Qwen 2.5/3, Gemma 3/4, Llama 3.2, LFM2.5 MoE, and RWKV-6/7** locally 

## 星数曲线

```mermaid
xychart-beta
    title "Puzzaks/PAIOS 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-19", "2026-12-21", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 175 --> 182
    line [176, 177, 178, 180, 181, 181]
```

2026-12-03 176 → 2027-01-01 181（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0e82009db995` · [字段定义](../../DATASET.md)*

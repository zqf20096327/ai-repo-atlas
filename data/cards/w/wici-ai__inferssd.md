# wici-ai/inferssd

⭐ 1,174 · C++ · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**从 SSD 流式加载 MoE 专家，让显存/内存不足也能本地跑大模型**

基于 llama.cpp 构建的本地推理引擎：以标准 GGUF 文件运行大型 MoE 模型，通过从 SSD 流式读取专家权重绕过内存/显存容量限制，提供浏览器聊天界面与 OpenAI 兼容 API。macOS 与 Windows 提供预编译安装包，Linux 从源码构建；README 列出 DeepSeek-V4.1-Flash-1017、Qwen3.8 Flash Next、Muse-Spark-Open 等已测试的 GGUF 量化文件及各档基准数据。API 默认无鉴权，同网段设备均可访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以标准 GGUF 文件从 SSD 流式读取 MoE 专家权重运行超大模型
- 提供浏览器聊天界面与 OpenAI 兼容 API（默认端口 8080）
- 支持 CUDA、ROCm、Vulkan、Metal 后端
- 提供 -hf 直接下载运行 Hugging Face GGUF 及桌面应用 WiCi Infer

## 适用场景

- 在内存/显存不足以容纳完整模型的机器上本地运行超大 MoE 模型
- 本地起一个 OpenAI 兼容 API 供其他客户端调用
- 在笔记本上通过 SSD 聊天运行 763B 级别量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L91: **4K prompt tier · 256 output tokens · decode measured over tokens 129–256.** All rates are in **token/s**; higher 

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1149 --> 1320
    line [1280, 1289, 1296, 1306, 1163, 1169, 1179, 1197, 1241, 1187, 1205, 1210, 1212, 1216, 1223, 1233, 1238, 1219, 1224, 1239, 1179, 1181, 1186, 1189, 1173, 1174]
```

2026-11-22 1,280 → 2026-12-21 1,174（-106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `034aeeb28047` · [字段定义](../../DATASET.md)*

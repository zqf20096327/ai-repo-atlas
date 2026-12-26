# wici-ai/inferssd

⭐ 1,084 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护

**从 SSD 流式加载 MoE 大模型、突破内存限制的本地推理运行时**

基于 llama.cpp 构建的推理引擎，通过从 SSD 流式读取 MoE 专家参数，运行超出 RAM/VRAM 容量的模型，使用标准 GGUF 文件。提供终端聊天、浏览器 Web UI 和 OpenAI 兼容 API（默认 127.0.0.1:8080，无鉴权）。macOS/Windows 提供预编译包，Linux 安装器从源码构建，另有无构建的 Docker 镜像；配套 WiCi Infer 桌面应用。首次运行会测量机器并自动管理内存，无内存配置项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 SSD 流式加载 MoE 专家，可运行超过 RAM/VRAM 容量的模型（README 列出至 1.1T 参数）
- 提供浏览器聊天界面与 OpenAI 兼容 API，可对接任何兼容客户端
- -hf 参数直接从 Hugging Face 下载并运行 GGUF 模型
- 支持 macOS Metal、Windows CUDA/Vulkan、Linux CUDA/ROCm/Vulkan

## 适用场景

- 在没有大内存的机器上本地运行大参数量 MoE 模型
- 在本地起一个 OpenAI 兼容接口给其他客户端调用
- 不想用终端时通过桌面应用下载模型并聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L72: # Or start the web UI and an OpenAI-compatible API at http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1063 --> 1257
    line [1163, 1169, 1179, 1197, 1241, 1187, 1205, 1210, 1212, 1216, 1223, 1233, 1238, 1219, 1224, 1239, 1179, 1181, 1186, 1189, 1173, 1174, 1175, 1179, 1187, 1079, 1080]
```

2026-11-27 1,163 → 2026-12-26 1,080（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `190e8968f7c0` · [字段定义](../../DATASET.md)*

# wici-ai/inferssd

⭐ 1,205 · C++ · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**从 SSD 流式加载 MoE 专家，跑超内存/显存的大模型**

基于 llama.cpp 构建的推理引擎，通过从 SSD 流式加载 MoE 专家权重，使模型体积超出 RAM/VRAM 时仍可运行；读取标准 GGUF 文件，提供终端聊天、浏览器 Web UI 及 OpenAI 兼容 API。macOS (Metal) 提供预编译包，Windows (CUDA/Vulkan) 同样有预编译包，Linux 从源码构建（支持 CUDA/ROCm/Vulkan），另有 NVIDIA GPU 的 Docker 镜像和无终端的桌面应用。已测试 DeepSeek、Qwen、Gemma 等多款 MoE 模型的多种量化版本。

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

- MoE 专家权重从 SSD 流式加载，模型可超出 RAM/VRAM 容量
- 读取标准 GGUF 文件，无内存参数配置
- 提供 OpenAI 兼容 API 与浏览器聊天界面
- 提供 macOS/Windows 预编译包、Linux 源码构建与 Docker 镜像

## 适用场景

- 在消费级显卡和有限内存的机器上运行数百 GB 的 MoE 大模型
- 本地起 OpenAI 兼容 API 供客户端调用
- 不想装开发工具链时用桌面应用下载模型并聊天

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L130: On macOS 15 or later on Apple silicon and on Windows 10 or 11 x64, the installer downloads the release's prebuilt 

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 0 --> 1436
    line [4, 146, 206, 363, 382, 391, 632, 1065, 1096, 1175, 1205, 1220, 1230, 1252, 1274, 1280, 1289, 1296, 1306, 1163, 1169, 1179, 1197, 1241, 1187, 1205]
```

2026-10-31 4 → 2026-12-04 1,205（+1,201）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `996a5fd9664d` · [字段定义](../../DATASET.md)*

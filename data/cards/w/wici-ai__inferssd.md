# wici-ai/inferssd

⭐ 1,186 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**从 SSD 流式加载 MoE 专家，跑超内存/显存的大模型**

基于 llama.cpp 构建的推理引擎，通过从 SSD 流式读取 MoE 专家权重，运行超出 RAM/VRAM 容量的大模型；读取标准 GGUF 文件，附带浏览器聊天界面与 OpenAI 兼容 API（默认 127.0.0.1:8080，无鉴权）。支持 macOS(Metal)、Windows(CUDA/Vulkan)、Linux(CUDA/ROCm/Vulkan)。安装方式：桌面应用 WiCi Infer（macOS/Windows 预编译包）；macOS/Linux 一键脚本；Windows 预编译包；Linux 从源码编译（约 2-12 分钟，需 Git、Python 3.9+、C/C++ 编译器、systemd cgroup v2、CUDA toolkit 或 ROCm HIP SDK），或用 Docker 镜像。README 列出已测试的 GGUF 模型清单及 2026 年 10 月的基准快照。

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

- 从 SSD 流式加载 MoE 专家，运行大于 RAM/VRAM 的模型
- 读取标准 GGUF 文件，提供浏览器聊天与 OpenAI 兼容 API
- 支持 Metal/CUDA/ROCm/Vulkan 多平台后端
- 提供无终端的桌面应用 WiCi Infer

## 适用场景

- 在显存/内存有限的机器上本地运行数百 GB 的 MoE 模型
- 通过 OpenAI 兼容 API 接入本地模型
- 在 Mac 统一内存或 DGX Spark 上部署大 MoE 推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L142: On macOS 15 or later on Apple silicon and on Windows 10 or 11 x64, the installer downloads the release's prebuilt 

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1149 --> 1320
    line [1220, 1230, 1252, 1274, 1280, 1289, 1296, 1306, 1163, 1169, 1179, 1197, 1241, 1187, 1205, 1210, 1212, 1216, 1223, 1233, 1238, 1219, 1224, 1239, 1179, 1181]
```

2026-11-18 1,220 → 2026-12-17 1,181（-39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f7dfe96865be` · [字段定义](../../DATASET.md)*

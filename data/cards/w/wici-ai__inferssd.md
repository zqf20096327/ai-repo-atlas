# wici-ai/inferssd

⭐ 1,187 · C++ · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**从 SSD 流式加载 MoE 专家，在内存不足时运行大模型**

基于 llama.cpp 构建的推理引擎，通过从 SSD 流式读取 MoE 专家权重，运行超出 RAM 或 VRAM 容量的 GGUF 模型，提供浏览器聊天界面与 OpenAI 兼容 API。列出经过测试的 GGUF 量化文件及基准测试数据。提供 macOS/Windows 桌面应用，命令行安装器在 Linux 上从源码构建，需 Git、Python 3.9+、C/C++ 编译器、systemd cgroup v2 及 CUDA/ROCm SDK；也提供免构建的 Docker 镜像。Apache-2.0 许可。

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

- 从 SSD 流式加载 MoE 专家，运行超过 RAM/VRAM 容量的模型
- 使用标准 GGUF 文件，支持多种量化版本
- 提供浏览器聊天界面与 OpenAI 兼容 API
- macOS (Metal)、Windows (CUDA/Vulkan)、Linux (CUDA/ROCm/Vulkan) 多后端

## 适用场景

- 在内存有限的机器上运行超大 MoE 模型
- 本地部署 OpenAI 兼容 API 供客户端调用
- macOS/Windows 用户通过桌面应用免终端使用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L142: On macOS 15 or later on Apple silicon and on Windows 10 or 11 x64, the installer downloads the release's prebuilt 

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1149 --> 1320
    line [1296, 1306, 1163, 1169, 1179, 1197, 1241, 1187, 1205, 1210, 1212, 1216, 1223, 1233, 1238, 1219, 1224, 1239, 1179, 1181, 1186, 1189, 1173, 1174, 1175, 1179, 1187]
```

2026-11-25 1,296 → 2026-12-24 1,187（-109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d181f01cdc50` · [字段定义](../../DATASET.md)*

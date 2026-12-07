# wici-ai/inferssd

⭐ 1,216 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**从 SSD 流式加载超大 MoE 模型的本地推理引擎**

基于 llama.cpp 构建的本地推理引擎，通过从 SSD 流式读取 MoE 专家权重，使超出内存或显存容量的 GGUF 模型得以运行；提供浏览器聊天界面与 OpenAI 兼容 API，端口 8080 无鉴权。macOS/Windows 提供预编译安装包，Linux 安装脚本从源码构建，需 Git、Python 3.9+、C/C++ 编译器、systemd cgroup v2 与 CUDA/ROCm SDK；NVIDIA GPU 下可用 Docker 镜像免构建。另提供基于该引擎的 WiCi Infer 桌面应用。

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

- 从 SSD 流式读取 MoE 专家权重，运行超出内存/显存的模型
- 基于 llama.cpp 与标准 GGUF 文件
- 提供浏览器聊天界面与 OpenAI 兼容 API（/v1）
- 支持多种量化格式（Unsloth/ISTA-DASLab/mrfakename 等发布版）

## 适用场景

- 在没有大内存的工作站上本地运行 763B/816B 级 MoE 模型
- 通过 OpenAI 兼容 API 给本地客户端接模型
- 在 DGX Spark、MacBook 等统一内存设备上加载大 GGUF 文件

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: **Run models larger than your RAM or VRAM.** InferSSD builds on llama.cpp to run large mixture-of-experts (MoE) mod
> L126: **Desktop app.** WiCi Infer is a free app for macOS (Apple silicon) and Windows (x64), built on InferSSD. It sets 
> L140: On macOS 15 or later on Apple silicon and on Windows 10 or 11 x64, the installer downloads the release's prebuilt 

## 星数曲线

```mermaid
xychart-beta
    title "wici-ai/inferssd 星数(近 27 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 96 --> 1416
    line [206, 363, 382, 391, 632, 1065, 1096, 1175, 1205, 1220, 1230, 1252, 1274, 1280, 1289, 1296, 1306, 1163, 1169, 1179, 1197, 1241, 1187, 1205, 1210, 1212, 1216]
```

2026-11-02 206 → 2026-12-07 1,216（+1,010）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ef37ddc6c7f9` · [字段定义](../../DATASET.md)*

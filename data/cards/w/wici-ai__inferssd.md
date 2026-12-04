# wici-ai/inferssd

⭐ 1,205 · C++ · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/wici-ai/inferssd) · [官网](https://wici.ai/wici-infer) · 组织维护 · 中文 README

**让个人用户从 SSD 运行超出内存/显存的 MoE 大模型**

基于 llama.cpp 的推理引擎，通过从 SSD 流式加载 MoE 专家权重，运行总参数量超过 RAM/VRAM 的大模型；读取标准 GGUF 文件，提供浏览器聊天界面与 OpenAI 兼容 API（默认 127.0.0.1:8080/v1，无鉴权）。macOS/Windows 提供预编译包与桌面应用 WiCi Infer，Linux 从源码构建（约 2-12 分钟，需 Git、Python 3.9+、C/C++ 编译器、systemd cgroup v2 及 CUDA 或 ROCm SDK），Linux 上也可直接使用预构建 Docker 镜像。已测试 DeepSeek-V4.1-Flash-1017、Qwen3.8 Flash Next 等模型的多种量化版本，并在四种硬件上给出与 llama.cpp 的 token/s 基准数据。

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

- 从 SSD 流式加载 MoE 专家，运行超出 RAM/VRAM 的模型
- 读取标准 GGUF 文件，支持 Unsloth/mrfakename 等多种量化
- 提供浏览器聊天界面与 OpenAI 兼容 API
- macOS Metal 与 Windows CUDA/Vulkan，Linux CUDA/ROCm（部分进行中）

## 适用场景

- 在没有大内存工作站的机器上运行 763B/816B 级 MoE 模型
- 本地启动兼容 OpenAI API 的推理服务供其他客户端调用
- 为不同 GPU/内存配置的机器挑选合适量化版本并测速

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `59532822943b` · [字段定义](../../DATASET.md)*

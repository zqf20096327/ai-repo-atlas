# dedene/Muse-Glimmer-1.5-30B-DGX-Spark

⭐ 4 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/dedene/Muse-Glimmer-1.5-30B-DGX-Spark) · 个人维护

**在单台 DGX Spark 上部署 Muse Glimmer 1.5 30B 的 Docker 部署套件**

一个在单台 NVIDIA DGX Spark 上运行 Meta Muse Glimmer 1.5 30B 模型的部署配置套件：通过 Docker Compose 一条命令构建 SGLang 镜像、下载 Meta 官方 NVFP4 权重与 DFlash-2 投机解码 drafter，并启动 OpenAI 兼容 API（支持推理、工具调用与图像输入）。附带 llama.cpp INT4 备选方案，以及工具调用参数解析修复与 prefill 提速补丁。README 记录了不同配置的速度测量与 agent 基准结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- docker compose 一键构建并启动 OpenAI 兼容 API
- 使用 Meta 原生 NVFP4 权重与 DFlash-2 drafter 投机解码
- 包含 llama.cpp INT4 备选方案（启动更快、内存占用更低）
- 自带功能检查脚本与长上下文召回测试

## 适用场景

- 在 DGX Spark 上本地部署 Muse Glimmer 1.5 供 agent 应用调用
- 对比不同推理后端与量化方案在本机速度
- 本地运行带图像输入与工具调用的 LLM API

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Serve Muse Glimmer 1.5 30B on one NVIDIA DGX Spark with SGLang. One command builds on SGLang's day-0 Glimmer image (
> L42: - **`llama.cpp/`:** the alternative on llama.cpp with Meta's INT4 GGUF. Starts in 20 seconds and needs less memory;

## 星数曲线

```mermaid
xychart-beta
    title "dedene/Muse-Glimmer-1.5-30B-DGX-Spark 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `db5d2f41eeda` · [字段定义](../../DATASET.md)*

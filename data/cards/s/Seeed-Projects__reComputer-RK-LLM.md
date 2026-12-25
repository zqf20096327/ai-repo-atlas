# Seeed-Projects/reComputer-RK-LLM

⭐ 10 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Seeed-Projects/reComputer-RK-LLM) · 组织维护 · 中文 README

**在 Rockchip 边缘开发板上以 Docker 部署 LLM/VLM 并提供 OpenAI 兼容 API**

面向 Seeed Studio reComputer（RK3576/RK3588）开发板的模型部署仓库：将预转换的 .rkllm/.rknn 格式 LLM 与 VLM 打包为 Docker 模型镜像，内置 FastAPI 服务器，暴露 OpenAI 兼容 API（LLM 另有 Ollama 兼容聊天端点）。仓库提供环境镜像与模型镜像两级构建、20+ 模型的量化定义表、环境变量配置、TTFT/TPOT 测速工具；要求 64 位 Linux、Docker 与 Buildx，容器需访问板载 NPU，使用 --privileged 挂载 /dev，未包含认证与 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容 API 与 Ollama 兼容聊天端点
- 覆盖 Qwen/Gemma/Llama/DeepSeek/MiniCPM 等 20+ 模型镜像定义，含 w4a16/w8a8 等量化标签
- 环境镜像与模型镜像分层构建，自定义模型可直接挂载 .rkllm 文件
- 内置 TTFT/TPOT 性能测速脚本

## 适用场景

- 在 reComputer 边缘板卡上离线部署本地大模型服务
- 为边缘设备应用提供 OpenAI 兼容的推理接口
- 比较不同量化格式在 NPU 上的推理速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Docker-based deployment for pre-converted large language models (LLMs) and
> L12: OpenAI-compatible APIs, with an Ollama-compatible chat endpoint for LLMs.
> L45: The environment image contains the pinned RKLLM/RKNN runtimes and API servers.

## 星数曲线

```mermaid
xychart-beta
    title "Seeed-Projects/reComputer-RK-LLM 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `de6b8b8d9ea1` · [字段定义](../../DATASET.md)*

# Hanzo-Huang/rkllm-docker

⭐ 26 · Python · 推送 2026-12-07 · [GitHub](https://github.com/Hanzo-Huang/rkllm-docker) · 个人维护

**在 Docker 中一键运行 RKLLM 模型的 Rockchip NPU 推理镜像集**

将 Rockchip RKLLM 运行时、RKNN Toolkit Lite、设备设置与 FastAPI 服务器打包为 linux/arm64 镜像，通过一条 docker 命令在 RK3576/RK3588 设备上运行预转换的 .rkllm/.rknn 模型，提供 OpenAI 兼容与 Ollama 兼容 HTTP API、流式响应、终端交互聊天与 SHA-256 校验。内置十余个 LLM 与 VLM 模型镜像，支持挂载自定义模型。README 自述为个人测试项目，非稳定发布或完整平台，存在 bug、API 兼容缺口与破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单条 docker 命令运行预转换 RKLLM 模型，内置十余个 LLM/VLM 模型镜像
- OpenAI 兼容与 Ollama 兼容 HTTP API，支持流式响应与交互式终端聊天
- 支持挂载自定义 .rkllm/.rknn 模型文件（MODEL_KIND 区分 llm/vlm）
- 模型镜像按平台与量化格式打标签，记录转换所用 RKLLM Toolkit 版本

## 适用场景

- 在 RK3576/RK3588 开发板上通过 OpenAI 兼容 API 提供 LLM 服务
- 对比不同模型与量化格式在 Rockchip NPU 上的表现
- 复现 NPU 推理实验环境

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: RKLLM Docker packages the Rockchip RKLLM runtime, RKNN Toolkit Lite, device setup, and a FastAPI server into `linux/
> L21: Run pre-converted RKLLM models on Rockchip NPUs in reproducible ARM64
> L28: - LLM images with OpenAI-compatible and Ollama-compatible APIs

## 星数曲线

```mermaid
xychart-beta
    title "Hanzo-Huang/rkllm-docker 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-12-02", "2026-12-17", "2026-12-19"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-20 23 → 2026-12-19 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `49462793747e` · [字段定义](../../DATASET.md)*

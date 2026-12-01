# llmmanorg/llmman

⭐ 609 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 个人维护

**一条命令让任意 agent 跑在本地或托管模型上，模型以 OCI 镜像存储**

以 CLI/守护进程形式提供的模型运行与分发工具：把模型打包为标准 OCI 镜像存入任意容器镜像仓库（Docker Hub/GHCR/quay/Harbor/自托管），从 Hugging Face 等源直接 transfer 到自有 registry，支持 cosign 签名与 pull 时校验。启动本地推理（llama.cpp/vllm/sglang/mlx-lm）后以一个端点同时提供 Ollama/OpenAI/Anthropic 兼容 API，供 Claude Code、Codex 等客户端指向本地或托管模型。多个 serve 守护进程可组成聚合池。Linux/macOS/Windows/Android 提供 CLI、桌面托盘应用与容器镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型以标准 OCI 镜像存储，可在任意容器 registry 间 transfer 与签名验证
- llmman serve 提供 Ollama、OpenAI、Anthropic 三种兼容 API 端点
- 本地后端使用上游 llama.cpp / vllm / sglang / mlx-lm，支持 GGUF 与 safetensors
- 多台机器的 serve 守护进程聚合为单一端点；另有 llmman-csi 可将模型挂载进 Kubernetes Pod

## 适用场景

- 让 Claude Code 等编码 agent 指向本地运行的模型
- 把模型从 Hugging Face 直转到自有 registry，用于内网/合规环境
- 在多台机器间池化 GPU，对外呈现一个推理端点
- 用现有容器镜像基础设施管理模型的分发与签名

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L40:  `llama-server` already on your `PATH`), `vllm`, `sglang` and `mlx-lm` as-is, serving

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 22 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 565 --> 613
    line [572, 573, 575, 577, 569, 584, 588, 589, 590, 591, 592, 595, 597, 598, 599, 600, 603, 605, 607, 608, 609, 609]
```

2026-10-29 572 → 2026-12-01 609（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `d8d7e7838f1e` · [字段定义](../../DATASET.md)*

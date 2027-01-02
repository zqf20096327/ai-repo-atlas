# llmmanorg/llmman

⭐ 643 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**以 OCI 镜像分发模型、一键在本地或托管后端运行 Agent 的工具**

llmman 将模型打包为标准 OCI 镜像存储在任意容器仓库（Docker Hub、GHCR、quay、Harbor、自托管），并启动本地推理服务器（自动获取对应 GPU 的 llama.cpp 发布版，或使用 vllm/sglang/mlx-lm），再用一条命令把 Claude Code、Codex、OpenCode 等 Agent 指向该模型或托管 provider。支持模型在仓库间直接 transfer（不落本地）、cosign 签名验证、静态扫描隐藏恶意负载、多节点 serve 组成聚合池，以及 CSI 驱动在 Kubernetes 挂载模型。提供脚本、brew/scoop、cargo、桌面应用、Android APK 与容器镜像安装。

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

- 模型以标准 OCI Image Layout 存储，push 到任意容器仓库即可被 llmman run
- 一条命令启动本地推理服务器并 exec Agent（支持 Claude Code/Codex/OpenCode）
- serve 提供 Ollama/OpenAI/Anthropic 兼容端点，命令可用 --provider 切换托管后端
- cosign 签名验证与 llmman scan 静态扫描模型文件中的隐藏负载

## 适用场景

- 在自有机器上用本地模型运行 Claude Code 等 Agent
- 把 Hugging Face 模型直接转到自有 registry，供离线/合规环境分发
- 多台机器组成推理池对外暴露一个端点
- 在 Kubernetes 中以 CSI 卷挂载模型给 vLLM/llama.cpp 读取

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run any agent on any model.
> L14: That starts a local inference server, fetches the tested `llama.cpp` release for
> L133: llmman serve                          # an Ollama/OpenAI/Anthropic-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 607 --> 644
    line [610, 611, 613, 615, 616, 623, 627, 630, 631, 632, 633, 634, 635, 637, 638, 639, 641, 641]
```

2026-12-04 610 → 2027-01-02 641（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `516054642e92` · [字段定义](../../DATASET.md)*

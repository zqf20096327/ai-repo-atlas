# llmmanorg/llmman

⭐ 627 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**一条命令让各类编码 Agent 在本地或托管模型上运行**

以 Rust 编写的命令行工具，把模型打包为标准 OCI 镜像存储于任意容器镜像仓库，并通过 `launch`/`run`/`serve` 等命令在本地推理后端（llama.cpp、vllm、sglang、mlx-lm）或托管提供商上启动 Claude Code、Codex、OpenCode 等 Agent。支持模型跨仓库直传、cosign 签名验证、静态恶意负载扫描、多机 serve 聚合，以及 Kubernetes CSI 挂载。提供 curl 安装脚本、Homebrew/Scoop/Cargo 包及桌面应用。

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

- 模型以标准 OCI Image Layout 存储，可推送至 Docker Hub/GHCR/quay/Harbor 等任意仓库
- 一条命令启动 Agent：自动拉取 llama.cpp 发行版、加载模型并对接 Agent
- cosign 格式签名验证与静态模型恶意内容扫描（llmman scan）
- 多台 serve 守护进程组成聚合端点，按模型加载情况路由请求

## 适用场景

- 在本地 GPU 上一条命令把 Claude Code/OpenCode 指向自选模型
- 把 Hugging Face 模型直传自有镜像仓库以适配气隙与合规环境
- 对拉取的模型做签名校验与静态恶意负载扫描
- 在 Kubernetes 中以 CSI 卷方式把模型挂载给 vLLM/SGLang 使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L31: - **Provider agnostic.** The same `launch`, `run` and `list` commands work
> L41:  `llama-server` already on your `PATH`), `vllm`, `sglang` and `mlx-lm` as-is, serving

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 587 --> 630
    line [590, 591, 592, 595, 597, 598, 599, 600, 603, 605, 607, 608, 609, 610, 611, 613, 615, 616, 623, 627, 627]
```

2026-11-14 590 → 2026-12-13 627（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `4a58f8f58405` · [字段定义](../../DATASET.md)*

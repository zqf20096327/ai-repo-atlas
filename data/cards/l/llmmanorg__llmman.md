# llmmanorg/llmman

⭐ 634 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**一行命令让各 Agent 运行本地或托管模型，模型以 OCI 镜像存储**

以 Rust 编写的命令行工具（亦提供桌面应用与 Android 包），在 Claude Code、Codex、OpenCode 等 Agent 与模型之间建立统一接入层：一条命令拉起本地推理服务（llama.cpp、vllm、sglang、mlx-lm），加载模型并启动 Agent。模型以标准 OCI 制品形式存储于任意容器镜像仓库，支持从 Hugging Face 直接 transfer 到自建 registry、cosign 签名校验、静态恶意载荷扫描，以及多节点 serve 聚合成单一端点。提供 Ollama/OpenAI/Anthropic 兼容接口与 CSI 驱动挂载模型。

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

- 一条命令启动本地推理服务并 exec Agent（launch/run/serve）
- 模型以标准 OCI Image Layout 存储于 Docker Hub、GHCR、quay、Harbor 等任意 registry
- Hugging Face 到 OCI registry 的免落地 transfer，支持 cosign 签名与 verify 信任策略
- llmman scan 静态扫描模型文件中的隐藏载荷（聊天模板、tensor 后数据、pickle 操作码等）

## 适用场景

- 在气隙或合规环境内通过自有 registry 分发和管理模型
- 让 Claude Code / OpenCode 等编程 Agent 跑在本机开源模型上
- 把多台机器的 serve 守护进程聚合成一个推理端点
- 为 Kubernetes Pod 以 CSI 卷方式挂载模型目录供 vLLM 等读取

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L31: - **Provider agnostic.** The same `launch`, `run` and `list` commands work
> L127: llmman serve                          # an Ollama/OpenAI/Anthropic-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 596 --> 637
    line [599, 600, 603, 605, 607, 608, 609, 610, 611, 613, 615, 616, 623, 627, 630, 631, 632, 633, 634]
```

2026-11-24 599 → 2026-12-23 634（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `ba7bd5d4d663` · [字段定义](../../DATASET.md)*

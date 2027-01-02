# llmmanorg/llmman

⭐ 641 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 个人维护

**给开发者一条命令在任意模型上运行 coding agent 的工具**

以 Rust/Cargo 分发的命令行工具：将模型打包为标准 OCI 镜像存放在任意容器仓库，llmman run/launch 按引用拉取模型并启动本地推理服务，再把 Claude Code、Codex、OpenCode 等 agent 指向它。同一组命令兼容本地与托管 provider（--provider）；serve 提供 Ollama/OpenAI/Anthropic 兼容端点；多个 serve 守护进程可聚合为单一端点。附带 cosign 签名验证、模型静态扫描、Kubernetes CSI 挂载与桌面应用。源码安装需 Go 1.27.3+ 与 Rust。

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

- 模型以标准 OCI artifact 存储于 Docker Hub/GHCR/quay/Harbor 等任意仓库
- llmman serve 提供 Ollama/OpenAI/Anthropic 兼容端点，多节点可聚合
- cosign 签名验证与 llmman scan 静态恶意负载扫描
- 支持图像/视频/音频生成模型与 llmman-csi Kubernetes 挂载

## 适用场景

- 一条命令让 coding agent 跑在自己本地机器的模型上
- 把 Hugging Face 模型直接转入自有镜像仓库做气隙/合规分发
- 用现有容器镜像基础设施管理、签名与分发模型
- 多台机器聚合为一个推理端点供 agent 调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run any agent on any model.
> L14: That starts a local inference server, fetches the tested `llama.cpp` release for
> L31: - **Provider agnostic.** The same `launch`, `run` and `list` commands work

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `21c6ecf9bf4a` · [字段定义](../../DATASET.md)*

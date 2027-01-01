# llmmanorg/llmman

⭐ 641 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**一行命令在任意模型上运行任意 agent 的模型运行时工具**

以 Rust/Go 编写的 CLI 工具，将模型打包为标准 OCI 制品存储于任意容器镜像仓库（Docker Hub/GHCR/quay/Harbor），并用统一的 launch/run/serve 命令把 Claude Code、Codex、OpenCode 等 agent 指向本地推理（llama.cpp/vllm/sglang/mlx-lm）或托管 provider。多节点 serve 守护进程可聚合为单一端点；支持 cosign 签名验证、静态恶意载荷扫描、Hugging Face 直转 OCI registry，以及 Kubernetes CSI 挂载与 Helm 清单生成。适合需要模型供应链治理（签名、镜像、离线环境）的工程团队。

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

- 模型以标准 OCI Image Layout 存储，可推送至任意容器镜像仓库
- 统一命令在本地模型与托管 provider 间切换（--provider baseten/groq 等）
- 多个 serve 守护进程聚合为一个端点，按负载路由请求
- 内置 cosign 签名验证与模型静态恶意载荷扫描

## 适用场景

- 在内网或合规受限环境中通过自有 registry 分发并验证模型
- 让本地 agent CLI 直接调用本机 GPU 上的开源模型
- 把多台机器的 GPU 池聚合成一个推理端点
- 在 Kubernetes 中以 CSI 卷挂载模型供 vLLM/llama.cpp 读取

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L14: That starts a local inference server, fetches the tested `llama.cpp` release for
> L40: - **Vanilla everything.** Upstream `llama.cpp` releases (or the

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 607 --> 644
    line [610, 611, 613, 615, 616, 623, 627, 630, 631, 632, 633, 634, 635, 637, 638, 639, 641]
```

2026-12-03 610 → 2027-01-01 641（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4c7b57952346` · [字段定义](../../DATASET.md)*

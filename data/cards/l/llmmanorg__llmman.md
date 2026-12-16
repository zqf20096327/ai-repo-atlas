# llmmanorg/llmman

⭐ 632 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**一条命令让任意 agent 跑在本地或托管模型上，模型以 OCI 镜像分发**

面向 agent 用户的模型运行与分发工具：为 Claude Code、Codex、OpenCode 等 agent 启动本地推理服务（自动获取 llama.cpp、或使用 vllm/sglang/mlx-lm），也可通过 --provider 指向托管服务商。模型以标准 OCI 制品存储在任意容器仓库，支持从 Hugging Face 直传自有 registry、cosign 签名验证、静态恶意负载扫描；serve 提供 Ollama/OpenAI/Anthropic 兼容端点，多 daemon 可聚合为一个端点，另有 CSI 驱动供 Kubernetes 挂载模型。提供脚本、Homebrew、Scoop、Cargo、桌面应用、APK 与容器等多种安装方式。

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

- 模型以标准 OCI 制品存储，可推送至 Docker Hub/GHCR/quay/Harbor 等任意仓库
- 统一 launch/run/list 命令，本地模型与托管 provider（--provider baseten/groq）共用
- 支持 transfer 直传、cosign 签名验证与 llmman scan 静态恶意负载扫描
- 多个 serve daemon 可聚合，按模型加载情况路由请求

## 适用场景

- 让 Claude Code/OpenCode 等 agent 使用本地运行的模型
- 把模型从 Hugging Face 直转入自有 registry 供合规环境使用
- 用容器仓库现有的镜像/签名/访问控制体系管理模型分发
- 在 Kubernetes 中以 CSI 卷方式向 vLLM/llama.cpp 挂载模型目录

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L7: Claude Code, Codex, OpenCode and friends, pointed at a model
> L40: - **Vanilla everything.** Upstream `llama.cpp` releases (or the
> L179: Models are packaged as standard OCI artifacts and stored in any compatible

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 587 --> 636
    line [591, 592, 595, 597, 598, 599, 600, 603, 605, 607, 608, 609, 610, 611, 613, 615, 616, 623, 627, 630, 631, 632]
```

2026-11-17 591 → 2026-12-16 632（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `62b63c5d1fc9` · [字段定义](../../DATASET.md)*

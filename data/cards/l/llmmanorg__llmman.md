# llmmanorg/llmman

⭐ 623 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 个人维护

**一条命令让 agent 跑在本地或托管模型上，模型以 OCI 镜像分发**

一个 CLI 与守护进程工具：为 Claude Code、Codex、OpenCode 等 agent 启动本地推理服务（自动获取对应 GPU 的 llama.cpp 发行版、vllm、sglang、mlx-lm），或将命令指向 --provider 指定的托管服务。模型以标准 OCI 制品存储于任意容器镜像仓库，支持 pull/transfer/push、cosign 格式签名与 pull 时信任策略校验、静态恶意载荷扫描，多个 serve 守护进程可聚合成一个端点。安装覆盖 Linux/macOS/Windows/Android，另有托盘桌面应用与 Kubernetes CSI 驱动。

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

- 模型打包为标准 OCI Image Layout，可推送到 Docker Hub/GHCR/quay/Harbor/自建仓库
- llmman serve 提供 Ollama/OpenAI/Anthropic 兼容端点
- cosign 签名与 [verify] pull 信任策略，llmman scan 静态检测模型内隐藏载荷
- 多机 daemon 聚合：请求路由到已加载模型或资源最充裕的节点

## 适用场景

- 让本地模型驱动 Claude Code 等 agent，无需修改 agent 配置
- 把模型从 Hugging Face 直传自有镜像仓库，服务离线/合规环境
- 对拉取的模型做签名校验与恶意文件扫描
- 用 Kubernetes CSI 卷把模型目录挂载给 vLLM/llama.cpp

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Run any agent on any model.
> L14: That starts a local inference server, fetches the tested `llama.cpp` release for
> L40: - **Vanilla everything.** Upstream `llama.cpp` releases (or the

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 585 --> 626
    line [588, 589, 590, 591, 592, 595, 597, 598, 599, 600, 603, 605, 607, 608, 609, 610, 611, 613, 615, 616, 623]
```

2026-11-11 588 → 2026-12-10 623（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `db46cee71399` · [字段定义](../../DATASET.md)*

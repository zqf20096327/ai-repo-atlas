# llmmanorg/llmman

⭐ 632 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**一条命令让任意 agent 跑在本地或托管模型上，模型以 OCI 镜像分发**

llmman 是一个 CLI/守护进程工具：启动本地推理服务（上游 llama.cpp、vllm、sglang、mlx-lm 原样运行）后将 Claude Code、Codex、OpenCode 等 agent 指向该端点，也可经 --provider 指向托管服务。模型打包为标准 OCI 工件存于任意容器镜像仓库，支持 pull/transfer/push、cosign 签名验证、静态恶意载荷扫描，多节点 serve 守护进程可聚合为一个端点。另提供桌面托盘应用、Android APK 与 CSI 驱动。源码构建需 Go 与 Rust。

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
- cosign 格式签名与 pull 时验证策略，附带静态模型恶意载荷扫描
- 多个 llmman serve 守护进程聚合，请求路由到已加载模型或资源最多的节点
- 支持图像/视频/音频扩散模型与 --ask 决策型问答，serve 暴露 Ollama/OpenAI/Anthropic 兼容端点

## 适用场景

- 在内网或合规环境用自己的镜像仓库分发和拉取模型
- 一条命令让编码 agent 跑在本地 GPU 上的开源模型
- 用签名与扫描策略约束团队可拉取的模型来源
- 把笔记本、工作站等多台机器聚合为一个模型端点

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L31: - **Provider agnostic.** The same `launch`, `run` and `list` commands work
> L127: llmman serve                          # an Ollama/OpenAI/Anthropic-compatible endpoint
> L293: ### Compared with Ollama

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 594 --> 635
    line [597, 598, 599, 600, 603, 605, 607, 608, 609, 610, 611, 613, 615, 616, 623, 627, 630, 631, 632, 632]
```

2026-11-20 597 → 2026-12-19 632（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `eea4077df227` · [字段定义](../../DATASET.md)*

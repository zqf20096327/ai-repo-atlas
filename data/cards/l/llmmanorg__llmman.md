# llmmanorg/llmman

⭐ 610 · Rust · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 个人维护

**以 OCI 镜像存模型，一条命令让 agent 跑任意模型**

面向 agent 用户的模型运行与分发管理工具：将模型打包为标准 OCI 制品存储于任意容器 registry（Docker Hub/GHCR/quay/Harbor），支持从 Hugging Face 一键 transfer 到自有仓库；launch 命令拉起 llama.cpp/vllm/sglang/mlx-lm 等推理后端并在其上运行 Claude Code、Codex、OpenCode 等 agent；serve 提供 Ollama/OpenAI/Anthropic 兼容端点，多 daemon 可聚合为统一节点池。附带 cosign 签名验证、静态恶意载荷扫描与 Kubernetes CSI 挂载。安装覆盖脚本、brew、scoop、cargo、docker、桌面应用与 Android APK。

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

- 模型以标准 OCI Image Layout 存储于任意容器 registry，无自建仓库协议
- launch 一条命令启动本地推理服务并 exec agent（Claude Code/Codex/OpenCode）
- serve 端点同时兼容 Ollama、OpenAI、Anthropic 三种 API
- cosign 签名验证与 llmman scan 静态扫描模型文件中的隐藏载荷

## 适用场景

- 在一台命令里让 Claude Code 使用本地 GPU 上的开源模型
- 把模型从 Hugging Face 直推自有 registry，适配离线与合规环境
- 多台机器组成一个推理端点，按负载分配请求
- 在 Kubernetes 中以 CSI 卷方式给 vLLM/llama.cpp 挂载模型目录

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L39: - **Vanilla everything.** Upstream `llama.cpp` releases (or the
> L122: llmman serve                          # an Ollama/OpenAI/Anthropic-compatible endpoint

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 21 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 565 --> 614
    line [573, 575, 577, 569, 584, 588, 589, 590, 591, 592, 595, 597, 598, 599, 600, 603, 605, 607, 608, 609, 610]
```

2026-10-30 573 → 2026-12-02 610（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `6d2023a90d21` · [字段定义](../../DATASET.md)*

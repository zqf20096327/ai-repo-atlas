# llmmanorg/llmman

⭐ 637 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**本地或托管模型上运行各类 coding agent 的命令行工具**

以 Rust/Go 编写的 CLI 工具：将模型打包为标准 OCI 镜像存放在任意容器 registry（Docker Hub、GHCR、quay、Harbor、自建镜像源），一条命令启动本地推理后端（llama.cpp/vllm/sglang/mlx-lm）并让 Claude Code、Codex、OpenCode 等 agent 指向该模型。支持从 Hugging Face 直接拉取、registry 间免落盘 transfer、cosign 签名验证、静态恶意载荷扫描，多个 serve 守护进程可组成聚合池。目标用户是需要本地推理与模型供应链管理的开发者及合规/气隙环境。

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

- 模型以标准 OCI artifact 存储，可推送到任意容器 registry，复用现有镜像供应链基础设施
- 一条命令拉取并启动 llama.cpp 等推理后端，自动匹配 GPU 获取对应构建
- 支持 Claude Code/Codex/OpenCode 等 agent 指向本地或托管 provider，同一套命令
- 附带模型签名验证（cosign 格式）与静态恶意载荷扫描

## 适用场景

- 在气隙或合规环境中通过自有 registry 分发和校验模型
- 用本地 GPU 运行 GGUF 模型给 coding agent 使用
- 在多台机器间组成推理池，统一为一个端点
- 拉取模型前扫描 chat template 中的隐藏载荷

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5:  Run any agent on any model.
> L14: That starts a local inference server, fetches the tested `llama.cpp` release for
> L41:  `llama-server` already on your `PATH`), `vllm`, `sglang` and `mlx-lm` as-is, serving

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 597 --> 638
    line [600, 603, 605, 607, 608, 609, 610, 611, 613, 615, 616, 623, 627, 630, 631, 632, 633, 634, 635]
```

2026-11-25 600 → 2026-12-24 635（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `1dd4b6354bf1` · [字段定义](../../DATASET.md)*

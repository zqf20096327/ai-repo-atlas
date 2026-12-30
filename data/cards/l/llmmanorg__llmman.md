# llmmanorg/llmman

⭐ 638 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/llmmanorg/llmman) · [官网](https://llmmanorg.github.io/) · 组织维护

**面向开发者的模型分发与推理调度 CLI：以 OCI 镜像存取模型并启动 agent**

llmman 将模型打包为标准 OCI artifact，可从 Hugging Face、ModelScope、magnet 链接等来源 pull，并 transfer 到任意 OCI registry（Docker Hub/GHCR/quay/Harbor），支持 cosign 签名验证与静态恶意内容扫描。launch 命令自动获取 llama.cpp 等运行时、启动本地推理服务并在其上运行 Claude Code/Codex/OpenCode 等 agent；同一命令可通过 --provider 指向托管服务。serve 提供 Ollama/OpenAI/Anthropic 兼容端点，多个 serve 守护进程可组池。另提供桌面托盘应用、Android APK 与 Kubernetes CSI 驱动。安装覆盖 Linux/macOS/Windows 脚本、Homebrew、Scoop、Cargo、RPM 与容器镜像。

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

- 模型以标准 OCI Image Layout 存储，可用现有容器 registry 与签名基础设施
- launch 一条命令启动本地推理服务并运行 Claude Code/Codex/OpenCode 等 agent
- llmman scan 对模型文件做静态恶意载荷检查（chat 模板、张量后字节、pickle 操作码等）
- llmman-csi 驱动可将 ModelPack artifact 只读挂载进 Kubernetes pod

## 适用场景

- 将模型从 Hugging Face 直接转到自建 registry，用于离线与合规环境
- 在本地机器上用一条命令让 agent 跑在自选开源模型上
- 用现有容器供应链的签名与访问控制管理模型分发
- 多台机器组池，对外呈现单一推理端点

## 场景标签

 · 领域:LLM 基础设施/模型分发与推理

## 证据(README 行号)

> L5:  Run any agent on any model.
> L14: That starts a local inference server, fetches the tested `llama.cpp` release for
> L31: - **Provider agnostic.** The same `launch`, `run` and `list` commands work
> L182: Models are packaged as standard OCI artifacts and stored in any compatible

## 星数曲线

```mermaid
xychart-beta
    title "llmmanorg/llmman 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 607 --> 640
    line [609, 610, 611, 613, 615, 616, 623, 627, 630, 631, 632, 633, 634, 635, 637, 638, 638]
```

2026-12-01 609 → 2026-12-30 638（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `6dbd5ec917a3` · [字段定义](../../DATASET.md)*

# inclavare-containers/confidential-agent

⭐ 13 · Rust · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/inclavare-containers/confidential-agent) · 组织维护 · 中文 README

**把 AI Agent 部署到阿里云 Intel TDX 机密虚拟机运行**

提供一条命令将 OpenClaw、Hermes、Codex、Claude Code 等 Agent 部署到阿里云 Intel TDX 机密虚拟机的工具链。机制包括：AppSpec 声明式 YAML 构建加密镜像（UKI + dm-verity）、启动时远程证明、证明通过后注入 API Key 等机密、TNG 可信加密隧道、cai-pep 工具调用沙箱，以及 ECS/VPC/OSS 云资源自动创建清理。依赖阿里云账号与部署机，快速开始基于 Alibaba Cloud Linux 3（x86_64）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令部署机密 OpenClaw 等 8 种 Agent
- 全盘加密 + 远程证明，机密仅在证明通过后注入
- 参考值可发布到 Sigstore Rekor 透明日志供第三方审计
- cai-pep 将 exec 工具调用置于无网络只读沙箱

## 适用场景

- 在云上运行 Agent 时保护对话、API Key 不被平台和运维看到
- 部署加密模型的安全推理服务
- 把自定义 Agent 打包进 TEE

## 场景标签

 · 领域:安全/机密计算基础设施

## 证据(README 行号)

> L3: Confidential Agent（CA）把 AI Agent 放进阿里云 Intel TDX 机密虚拟机运行。镜像可度量，启动可证明，机密在远程证明通过后才下发。
> L6: - **对开发者**：用一份声明式 YAML（AppSpec）描述自己的 Agent，CA 负责构建加密镜像、创建云资源、远程证明、注入机密和建立可信隧道。

## 星数曲线

```mermaid
xychart-beta
    title "inclavare-containers/confidential-agent 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c584df12724e` · [字段定义](../../DATASET.md)*

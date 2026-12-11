# romanklis/openclaw-contained

⭐ 32 · Python · NOASSERTION · 推送 2026-11-10 · [GitHub](https://github.com/romanklis/openclaw-contained) · 个人维护

**为 OpenClaw agent 提供沙箱隔离与人工审批的编排平台**

TaskForge 是独立的编排层，包装 OpenClaw agent 运行时：agent 在 Docker 容器（可选 gVisor）中以最小权限启动，安装新包、联网等能力需经人工审批，每次审批触发镜像重建；所有 LLM 调用记录请求/响应与 token 计数供审计。基于 Temporal 实现持久化工作流，支持 Ollama/Gemini/Anthropic/OpenAI 多供应商路由、Trivy 生成 SBOM 与漏洞扫描、按镜像类型的包白名单供应链治理，并提供 Open WebUI 聊天入口与 OpenAI 兼容 API 网关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- gVisor 沙箱隔离与基于能力的权限审批（human-in-the-loop）
- 审批触发不可变镜像重建，Trivy 自动生成 SPDX/CycloneDX SBOM
- Temporal 持久化工作流，可暂停/恢复并抗崩溃
- OpenAI 兼容 API 网关，Open WebUI 预接线

## 适用场景

- 安全运行会执行生成代码的 AI agent
- 对 agent 的 LLM 调用与依赖变更做完整审计
- 团队审批管控 agent 安装包与网络访问

## 场景标签

`网络安全` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Auditable Agent Orchestration for OpenClaw**
> L8: > TaskForge is an independent orchestration layer that wraps the OpenClaw agent runtime.
> L18: TaskForge runs AI agents in sandboxed Docker containers with **capability-based security**.

## 星数曲线

```mermaid
xychart-beta
    title "romanklis/openclaw-contained 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-05", "2026-12-06", "2026-12-11"]
    y-axis "stars" 31 --> 34
    line [32, 33, 32, 32]
```

2026-11-12 32 → 2026-12-11 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `63ee9afa38a7` · [字段定义](../../DATASET.md)*

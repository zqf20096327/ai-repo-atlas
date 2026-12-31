# loshithnaidu/VIGNA

⭐ 3 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/loshithnaidu/VIGNA) · 个人维护

**AI 生成可视化工作流的自托管自动化平台**

VIGNA 是自托管的节点式工作流自动化平台：将自然语言提示转换为结构化工作流，在可视化画布上编排节点，通过 SSE 实时查看执行状态，支持单节点调试与重试、人工审批检查点、取消与超时控制。平台提供加密凭据库、多租户隔离、Webhook 签名校验、SSRF 防护与 Docker 沙箱隔离执行不可信代码；AI 模型可配置本地 Ollama、NVIDIA API 或任意 OpenAI 兼容服务，无可用模型时回退到确定性规则生成；内置每用户每日 token/费用限额与执行历史保留策略。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言提示转换为节点式工作流，AI copilot 提供校验、优化建议与一键错误修复
- 多模型配置：本地 Ollama、NVIDIA Nemotron、任意 OpenAI 兼容服务，含自动故障转移
- Docker 沙箱执行不可信代码：只读文件系统、无网络、cap-drop=ALL 等加固措施
- 多租户隔离、加密凭据库、MFA、幂等运行与死信队列

## 适用场景

- 用自然语言快速搭建连接多个服务的自动化流程
- 自托管环境下离线运行工作流自动化
- 需要人工审批节点和逐节点调试的业务流程
- 团队协作的多租户工作流管理

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6: **VIGNA Automation** is an AI-first workflow automation platform that transforms plain-English instructions into str
> L68: Configure AI providers in `.env` (see `.env.example`). `NVIDIA_API_KEY` is the primary cloud model (Nemotron 3.5 Bo
> L118: - Disable cloud providers; workflow generation falls back to deterministic rule-based generation.

## 星数曲线

```mermaid
xychart-beta
    title "loshithnaidu/VIGNA 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `738448c4f58b` · [字段定义](../../DATASET.md)*

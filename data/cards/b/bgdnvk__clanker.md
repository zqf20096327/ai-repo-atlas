# bgdnvk/clanker

⭐ 381 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/bgdnvk/clanker) · [官网](https://clankercloud.ai/) · 个人维护

**面向云环境的 CLI 基础设施巡检/管理 agent 工具**

开源命令行工具，用于巡检与管理云基础设施，支持 AWS、GCP、Azure、Cloudflare、Kubernetes、Fly.io 等提供方。机制上分为静态只读 list 命令（无需 AI 解释）与 ask 流程（调用 OpenAI/Gemini/Cohere API 解答基础设施问题、生成部署计划并通过 maker/apply 应用）；onboarding 子命令扫描本地凭据与缺失的提供方 CLI 并给出官方安装指引；同时提供 MCP server（HTTP/stdio）、Clanker Cloud 托管工作区、单文件 HTML 应用部署与一次性沙箱任务。安装支持 Homebrew 与源码 make install（需 Go）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ask 流程生成基础设施变更计划（maker）并经 --apply 应用
- 静态 list 命令提供无需 AI 的只读资源清单
- 内置 MCP server，暴露 k8s 管理等 20+ 工具
- onboarding 扫描本地凭据与缺失提供方 CLI

## 适用场景

- 用自然语言查询账号下的云资源状态
- 为团队部署单文件 HTML 应用并分享链接
- 通过 MCP 让其他 agent 调用 clanker 的云与 K8s 操作
- 生成并执行基础设施变更计划

## 场景标签

 · 领域:云基础设施/DevOps 工具

## 证据(README 行号)

> L5: Clanker CLI is an open-source command-line tool for inspecting and managing cloud infrastructure. See the CLI docume
> L13: Ask questions about your infra (and optionally GitHub/etc). Clanker can inspect existing environments and also gene
> L146: Use static `list` commands for read-only inventory without AI interpretation:

## 星数曲线

```mermaid
xychart-beta
    title "bgdnvk/clanker 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-22", "2026-12-23"]
    y-axis "stars" 379 --> 382
    line [381, 380, 381, 381]
```

2026-11-24 381 → 2026-12-23 381（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `68d0f0c4765e` · [字段定义](../../DATASET.md)*

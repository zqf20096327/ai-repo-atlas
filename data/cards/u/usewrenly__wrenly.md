# usewrenly/wrenly

⭐ 23 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/usewrenly/wrenly) · [官网](https://usewrenly.org) · 组织维护

**自托管多栈 AI 应用生成器与团队工作区**

自托管的 AI 应用构建平台：团队通过对话描述或附加参考资料生成全栈 Web 应用，查看源码、在隔离 Docker 预览容器中验证，再部署到自有服务器。当前支持 Next.js 16 与 Laravel 13（FrankenPHP + PHP 8.4）两个技术栈，通过 MCP 扩展更多框架（Vue、Django 在路线图）。模型侧可接本地 Ollama、OpenAI 兼容 API 或本机 CLI 提供商，无遥测、无浏览器到 AI 的调用。部署链路含 Gitea、私有镜像仓库与 Coolify。当前为公开 beta（v0.1.0-beta.9）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多栈支持：Next.js 16 与 Laravel 13 端到端，经 MCP 扩展框架
- 本地 Ollama / OpenAI 兼容 API / 本机 CLI 三类模型接入，零遥测
- Dev/Prod 双 PostgreSQL：备份验证、迁移演练、生产变更显式审查
- 隔离 Docker 执行环境（校验期间阻断出站流量）与 Coolify 自托管部署

## 适用场景

- 团队在自有服务器上从提示词生成并迭代全栈应用
- 需要对生成代码做隔离预览与迁移审查后再上线
- 选择本地模型实现完全本地推理的应用开发

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: **An open-source, self-hosted, multistack AI app builder.**
> L41: - **Your models.** Connect local **Ollama**, OpenAI-compatible APIs, or opt-in local CLI providers (`codex`, `claud
> L46: - **Infrastructure you control.** Isolated Docker execution (`2 vCPU`, egress blocked during validation) and privat

## 星数曲线

```mermaid
xychart-beta
    title "usewrenly/wrenly 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 14 --> 24
    line [15, 20, 22, 23]
```

2026-12-24 15 → 2026-12-28 23（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e7f2b196ffa4` · [字段定义](../../DATASET.md)*

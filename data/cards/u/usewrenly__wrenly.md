# usewrenly/wrenly

⭐ 24 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/usewrenly/wrenly) · [官网](https://usewrenly.org) · 个人维护

**自托管多技术栈 AI 应用构建器与团队工作区**

自托管的开源 AI 应用构建器：团队成员通过描述或附加参考材料（截图/文本）生成全栈 Web 应用，经对话迭代、查看源码、在隔离 Docker 预览中验证后部署到自有服务器。支持 Next.js 16 与 Laravel 13（FrankenPHP + PHP 8.4）两个技术栈，模型可选本地 Ollama 或 OpenAI 兼容 API，提供 Dev/Prod 双 PostgreSQL、迁移审查、团队角色权限、GitHub 导入与 Coolify 部署。当前为 v0.1.0-beta.9 公测版，Linux x86_64 平台经 CLI 一键安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对话式生成全栈应用，隔离 Docker 预览验证后部署
- 模型可配置：本地 Ollama、OpenAI 兼容 API 或本地 CLI provider（codex/claude/gemini）
- Dev/Prod 分离 PostgreSQL，带备份验证与迁移演练
- Gitea + 私有镜像仓库 + Coolify 自托管部署链路

## 适用场景

- 团队在自有服务器上用 AI 生成并管理全栈 Web 应用
- 导入现有 GitHub 仓库在隔离沙箱中安全修改并推送 PR
- 需要零遥测、全本地推理的开发环境

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **An open-source, self-hosted, multistack AI app builder.**
> L14: its source, verify it in an isolated Docker preview, and deploy it on your own server.
> L44: - **Your models.** Connect local **Ollama**, OpenAI-compatible APIs, or opt-in local CLI providers (`codex`, `claud

## 星数曲线

```mermaid
xychart-beta
    title "usewrenly/wrenly 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 25
    line [15, 20, 22, 23, 24, 24]
```

2026-12-24 15 → 2027-01-02 24（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `b87d5586862e` · [字段定义](../../DATASET.md)*

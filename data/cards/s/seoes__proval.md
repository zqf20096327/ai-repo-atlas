# seoes/proval

⭐ 148 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/seoes/proval) · [官网](https://proval.app) · 个人维护

**自托管 LLM 代码审查代理：接入自有 Git 平台审查 PR 与 issue**

Proval 是部署在用户自己基础设施上的代码审查代理：连接 GitLab、Forgejo 或 GitHub，通过 webhook 读取 PR diff，将变更文件分组后由子代理并行调查，按严重程度汇总审查结果并支持行内评论与线程回复，也支持 issue 自动评论与回复。模型侧采用 BYO 方式，兼容 OpenAI/Anthropic API 与本地模型 API（Ollama、llama.cpp）。提供 Docker Compose/Docker/Kubernetes 部署方式，内置活动跟踪记录 token 用量，支持 OIDC 单点登录。存储使用 SQLite（WAL 模式），许可证为 AGPL-3.0。作者自述项目仍处早期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 GitLab、Forgejo、GitHub，Gitea/Codeberg 经 Forgejo 兼容 API 可用
- PR 审查按文件分组、子代理调查、按严重程度汇总，支持行内与多行评论
- BYO 模型：OpenAI/Anthropic API、Ollama、llama.cpp 或内部网关，可 OAuth 登录 ChatGPT/xAI 订阅
- OIDC 单点登录与 Require SSO 恢复密钥机制

## 适用场景

- 在个人 GitLab/homelab 上自托管代码审查，替代外部审查 SaaS
- 内网或隐私敏感环境中让本地模型审查 PR
- 为 issue 自动回复并与评论者进行线程讨论
- 按 token 用量跟踪各模型审查成本

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: A Self-hosted LLM code review agent. Connect it to your Git host, bring your own model, and let it review pull reque
> L17:  Proval works with OpenAI-compatible Chat Completions and Responses APIs and the Anthropic Messages API, so you can
> L28:  When a pull request gets a meaningful push (or a draft becomes ready), Proval reads the diff, groups changed files

## 星数曲线

```mermaid
xychart-beta
    title "seoes/proval 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2027-01-02"]
    y-axis "stars" 139 --> 149
    line [140, 141, 142, 143, 144, 145, 146, 145, 146, 147, 148, 148]
```

2026-12-04 140 → 2027-01-02 148（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `48dd1c55e47c` · [字段定义](../../DATASET.md)*

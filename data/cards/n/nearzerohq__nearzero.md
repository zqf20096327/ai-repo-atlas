# nearzerohq/nearzero

⭐ 14 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/nearzerohq/nearzero) · [官网](https://nearzero.dev) · 组织维护

**自托管 PaaS：Git 部署应用并以自然语言 Agent 完成服务器操作**

在用户自有 Linux 服务器上运行的开源 PaaS：从 GitHub/GitLab/Bitbucket/Gitea 推送即部署，运行 Postgres、MySQL、MongoDB、Redis 等数据库，自动备份与续签 HTTPS 证书，支持 Docker Compose 栈、回滚与预览地址。其 Agent 接受自然语言指令，可在策略约束下读取代码选构建方式部署、修复失败构建、经 SSH 执行服务器命令，且不接触密钥变量。一行脚本安装，底层为普通 Docker 容器；AGPL 3.0 许可，另提供付费企业托管服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Git 推送自动部署，12 种语言/运行时无需 Dockerfile 即可构建
- 自然语言 Agent 部署仓库、修复失败构建、经 SSH 执行命令并受策略约束
- 多种数据库托管、每周真实恢复测试的备份与自续签 Let's Encrypt 证书
- SSO（OIDC/SAML）、SCIM、审计日志，无遥测数据收集

## 适用场景

- 在自有服务器上部署与管理应用和数据库
- 用对话让 Agent 完成部署并自动排查失败构建
- 为团队配置多服务器、备份、告警与访问策略

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: Nearzero is the open source alternative to Vercel and Heroku that runs on servers you own. One command installs it.
> L105: Ask in plain words. The Agent reads your setup, does the work on your servers and stays inside the policies you se
> L114: It runs on your own key from OpenRouter, OpenAI, Anthropic, Google, xAI or Mistral. Everything the Agent does, you

## 星数曲线

```mermaid
xychart-beta
    title "nearzerohq/nearzero 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 15
    line [3, 11, 13, 14, 14]
```

2026-12-28 3 → 2027-01-02 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `cd64abc725d2` · [字段定义](../../DATASET.md)*

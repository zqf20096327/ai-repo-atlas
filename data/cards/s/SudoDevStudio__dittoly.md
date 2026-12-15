# SudoDevStudio/dittoly

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/SudoDevStudio/dittoly) · [官网](https://sudodevstudio.github.io/dittoly/) · 组织维护

**自托管工作流编排：AI 起草流程，人工审批后以个人权限运行**

Dittoly 是自托管的多应用流程编排平台：Super-Modules 连接应用，Flow 以自然语言描述后由 AI 起草，人工确认该版本后由引擎按原文执行，每名成员使用各自凭据，无权限的步骤由队友代跑。提供 npm 快速启动、本地 Node.js 运行与团队共享服务器 Docker 三种部署方式，依赖 PostgreSQL 与 RabbitMQ，支持 OIDC 单点登录。AI 起草器可选 Claude、Codex、Ollama CLI 或 API key，也可选 none。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述流程，AI 起草 Flow 后人工审批，引擎按审批版本执行
- 每名成员保留自有凭据，缺权限步骤由队友用其凭据执行单步
- AI 起草器可选 claude-cli、codex-cli、anthropic、openai、ollama 或 none
- npm 快速启动与团队共享服务器 Docker（HTTPS、OIDC、Caddy 证书）部署

## 适用场景

- 用自然语言描述跨应用流程并经人工审批后自动化运行
- 团队自托管编排，各成员以自己的账号权限执行各自步骤
- 服务器上以 Docker 部署带单点登录的共享编排实例

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Dittoly is self-hosted orchestration. **Super-Modules** connect your apps, **Flows** automate a process, and **Super
> L23: npx dittoly run --ai claude-cli   # choose the AI without being asked (claude-cli, codex-cli, anthropic, openai, ol

## 星数曲线

```mermaid
xychart-beta
    title "SudoDevStudio/dittoly 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-15 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `560587cd1f6b` · [字段定义](../../DATASET.md)*

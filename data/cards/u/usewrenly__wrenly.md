# usewrenly/wrenly

⭐ 24 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/usewrenly/wrenly) · [官网](https://usewrenly.org) · 个人维护

**自托管多栈 AI 应用搭建器与团队工作区**

Wrenly 是可自托管的开源 AI 应用搭建器：用户描述应用或附参考截图，经对话迭代生成全栈 Web 应用源码，在隔离 Docker 预览中验证后经 Coolify 部署到自控服务器。支持 Next.js 16 与 Laravel 13（FrankenPHP + PHP 8.4）两种技术栈，经 MCP 可扩展更多框架；模型可选本地 Ollama 或 OpenAI 兼容 API，提供 Dev/Prod 双 PostgreSQL、团队角色与权限、GitHub 导入、ZIP 导出。当前为公开 beta（v0.1.0-beta.9），Vue/Django 与 Figma/MCP 连接器在路线图中。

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

- 对话式生成全栈应用并支持源码检查、修订与 ZIP 导出
- 隔离 Docker 沙箱预览与 Dev/Prod PostgreSQL 迁移审查
- 接入本地 Ollama 或 OpenAI 兼容 API，零遥测
- 团队协作：Better Auth 账号、Owner/Editor/Viewer 角色与 Plan mode

## 适用场景

- 团队在自控服务器上用自然语言搭建并部署全栈 Web 应用
- 通过对话迭代生成 Next.js 或 Laravel 项目并审查数据库迁移
- 本地模型推理环境下私密运行 AI 应用搭建流程

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: **An open-source, self-hosted, multistack AI app builder.**
> L13: you control. Describe an app or attach a reference, refine it through conversation, inspect
> L14: its source, verify it in an isolated Docker preview, and deploy it on your own server.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5684260090e2` · [字段定义](../../DATASET.md)*

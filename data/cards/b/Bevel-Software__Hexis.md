# Bevel-Software/Hexis

⭐ 141 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Bevel-Software/Hexis) · [官网](https://demo.bevel.software/) · 组织维护

**组织级 AI agent 技能/工具/权限集中管理控制平面**

自托管、以 git 为存储层的 AI agent 内容控制平面：将技能、工具手册、上下文、权限与身份作为仓库中的文件集中管理，通过分支保护与审批流程实现变更评审，agent 经 MCP 连接读取其角色可见的内容。提供基于角色的访问控制、agent 提议修复的变更请求机制，支持 SSO、多租户与托管实例。核心为开源（Apache-2.0），部署依赖 Docker Compose 与一个 git 仓库，源码运行需 Node 22.13+ 与 Postgres 17。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- git 仓库即审计层：谁改了什么、何时、谁批准、如何回滚
- agent 经 MCP（Streamable HTTP）发现并加载已审批的技能与上下文
- 基于角色的细粒度访问控制，agent 权限受限于运行者
- 双向管理：用户可提议并审批新技能，agent 也可提交变更请求

## 适用场景

- 企业内集中管理团队共享的 agent 技能与工具手册
- 需要审批流控制 agent 内容变更的合规团队
- 让非技术成员也能浏览、提议和管理 agent 插件

## 场景标签

`知识库管理` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Git-backed control plane for AI-agent skills, tools, context, permissions and
> L86: Cline can connect directly to Hexis as a remote Streamable HTTP MCP server.
> L50: resolved per file, and it never holds the credentials it uses. Runs on your

## 星数曲线

```mermaid
xychart-beta
    title "Bevel-Software/Hexis 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 126 --> 142
    line [127, 128, 129, 131, 133, 134, 135, 136, 137, 139, 140, 141, 141]
```

2026-11-18 127 → 2026-12-17 141（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3e365d6cf821` · [字段定义](../../DATASET.md)*

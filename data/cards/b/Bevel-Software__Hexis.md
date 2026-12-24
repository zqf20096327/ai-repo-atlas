# Bevel-Software/Hexis

⭐ 143 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Bevel-Software/Hexis) · [官网](https://demo.bevel.software/) · 组织维护

**企业级 AI agent 技能/权限的 git 托管控制平面**

自托管、git 为存储层的 AI agent 内容控制平面：将团队的技能、工具手册、知识页与权限统一存放为 git 仓库中的文件，通过受保护分支的审批流程管理变更，代理（agent）也可提议修改并由人决定是否合入。对外以 MCP 服务器形式提供访问，agent 经 Streamable HTTP/OAuth 连接后只能读取其角色允许的内容，凭据不落入 agent 手中。支持 GitHub/GitLab/Bitbucket 等任意 git 主机镜像，通过 Docker Compose 部署，另有官方公共 demo 与托管实例选项。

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

- 技能/工具/权限以 git 文件存储，审计轨迹即存储层
- MCP 原生：Claude、Cline 等 agent 可远程连接读取内容
- 双向机制：非技术用户也可提议技能变更，受保护分支需 owner 审批
- Docker Compose 五分钟部署，支持自带反向代理与内置 Caddy HTTPS

## 适用场景

- 企业统一管理各团队 agent 可用的技能与知识库
- 按角色控制 agent 能读取哪些公司内容
- 让 agent 发现技能缺陷后提议修复，由人审批合入

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L8: **Git-backed control plane for AI-agent skills, tools, context, permissions and
> L9: identity. Self-hosted and MCP-native.**
> L86: Cline can connect directly to Hexis as a remote Streamable HTTP MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Bevel-Software/Hexis 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 128 --> 144
    line [129, 131, 133, 134, 135, 136, 137, 139, 140, 141, 142, 143, 143]
```

2026-11-25 129 → 2026-12-24 143（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ed18c339a4b4` · [字段定义](../../DATASET.md)*

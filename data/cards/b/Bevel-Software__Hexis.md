# Bevel-Software/Hexis

⭐ 141 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Bevel-Software/Hexis) · [官网](https://demo.bevel.software/) · 组织维护

**自托管 Git 化平台：集中管理组织 AI agent 的技能与权限**

Hexis 是 AI agent 技能、工具、上下文、权限与身份的集中管理控制平面，以 Git 仓库为存储层、以 MCP 为原生接口。技能与工具手册是可评审的文件，受保护分支的变更须经文件属主审批后生效，agent 也可提议修改。按文件粒度解析权限，agent 只能执行运行者可做的事且不持有凭据；支持角色访问控制与自托管部署（自有 SSO 之后）。提供 Docker Compose 五分钟部署与托管实例选项。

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

- 技能/工具/上下文以 Git 仓库文件存储，审计轨迹即存储层
- 受保护分支的变更须属主审批，agent 可提议修复并由人决定
- MCP 原生：Claude、Cline 等以远程 MCP 客户端接入
- 按文件粒度权限解析，agent 不持有其使用的凭据

## 适用场景

- 企业集中管理全员可用的 agent 技能与工具
- 非技术成员浏览、提议并审批技能变更
- 在自有基础设施与 SSO 之后运行 agent 内容平台

## 场景标签

`Agent 框架` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Git-backed control plane for AI-agent skills, tools, context, permissions and
> L9: identity. Self-hosted and MCP-native.**
> L11: One place where your company's AI plugins, tools and knowledge live: centrally
> L86: Cline can connect directly to Hexis as a remote Streamable HTTP MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Bevel-Software/Hexis 星数(近 15 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 124 --> 142
    line [125, 126, 127, 128, 129, 131, 133, 134, 135, 136, 137, 139, 140, 141, 141]
```

2026-11-14 125 → 2026-12-13 141（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `be5492532580` · [字段定义](../../DATASET.md)*

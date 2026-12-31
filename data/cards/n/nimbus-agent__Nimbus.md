# nimbus-agent/Nimbus

⭐ 13 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/nimbus-agent/Nimbus) · [官网](https://nimbus-agent.dev) · 组织维护

**面向 DevOps 值班的本地优先 AI Agent，聚合跨工具事件上下文**

面向生产系统值班工程师的开源本地优先 AI Agent：无头网关在本机维护覆盖源码、CI/CD、云基础设施、监控与事件管理的私有 SQLite 索引，多数查询不触网、100ms 内返回；所有写/发/删操作由执行器层的人审门拦截。未配置 LLM 时仍可从本地 git 历史回答问题；以 TypeScript/Bun 构建，AGPL-3.0 许可，提供 macOS/Linux 安装脚本与安装包，无托管云服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 索引，跨 5 个服务 5 万条目查询 100ms 内完成
- 执行器层 HITL 审批门，破坏性/出站操作逐次请求确认
- 双向 MCP：客户端驱动连接器，服务端经 21 个只读工具暴露本地索引
- BLAKE3 链式出站账本，凭据存于 OS 原生密钥库

## 适用场景

- 值班响应时一条查询获取跨服务事件上下文
- CVE 公告后扫描本地索引定位受影响仓库
- 从仪表盘到 dbt 模型到数仓表的跨栈血缘排查
- 经 MCP 客户端访问本机索引与内置 agent 工具

## 场景标签

 · 领域:DevOps/运维智能化

## 证据(README 行号)

> L27: Who wrote this line, when, and in which commit — answered from your local git history, with no LLM configured, no A
> L33: Nimbus is an open-source, local-first AI agent built for engineers who run systems in production. A headless **Nimb
> L45: - **local** — the SQLite index, the Vault, and the audit log all live on your machine. The cloud is a connector, no

## 星数曲线

```mermaid
xychart-beta
    title "nimbus-agent/Nimbus 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-02 10 → 2026-12-31 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `6da8f59bca22` · [字段定义](../../DATASET.md)*

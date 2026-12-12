# openMF/mcp-mifosx

⭐ 32 · Java · MPL-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/openMF/mcp-mifosx) · [官网](https://ai.mifos.community/)

**让 AI 代理通过 MCP 访问 Mifos X/Fineract 银行数据与操作**

为 Apache Fineract/Mifos X 银行后端提供 Model Context Protocol 服务端，以四种语言实现并保持功能对齐：Go（102 工具，支持 SSE/Stdio）、Rust（89 工具，含批量操作）、Python（76 工具）、Java（38 工具）。服务端无状态、不存储用户数据，所有操作经 Fineract 原生 RBAC 权限校验。面向 Mifos 生态开发者与 AI 代理框架集成者，需连接已有的 Fineract 实例运行，提供 Docker 镜像与 MCP Inspector 调试方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种语言实现（Go/Rust/Java/Python）共享同一套银行工具与 REST API 对齐
- 无状态设计：服务端不存储用户数据、PII 或 AI 记忆
- 所有工具调用经 Apache Fineract 原生 RBAC 权限校验
- 提供 MCP Inspector 调试命令与 Docker 镜像

## 适用场景

- 让 AI 代理代为执行开户、贷款申请、审批与存取款等银行操作
- 为 Mifos X WebApp copilot 接入 MCP 工具层
- 在代理框架中为 KYC、贷款审核等流程提供 Fineract 工具

## 场景标签

 · 领域:金融科技/银行基础设施

## 证据(README 行号)

> L3: This project provides Model Context Protocol (MCP) for the Mifos X Ecosystem, enabling AI agents to access financial
> L13: The Mifos MCP Server acts as a standalone, stateless integration tier that bridges any AI assistant or agent framew
> L22: This repository is **framework-agnostic**. The client (LLM brain, UI, memory) lives in a separate repository. Any M

## 星数曲线

```mermaid
xychart-beta
    title "openMF/mcp-mifosx 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-20", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-12"]
    y-axis "stars" 27 --> 33
    line [28, 29, 30, 32, 31, 32, 32]
```

2026-11-13 28 → 2026-12-12 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `4f467fa97e7b` · [字段定义](../../DATASET.md)*

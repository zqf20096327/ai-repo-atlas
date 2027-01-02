# okou-ai/okou

⭐ 1,173 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/okou-ai/okou) · [官网](https://www.okou.ai/mcp) · 组织维护

**给 agent 一个 MCP 入口，接入本机、6,000+ 应用与云端电脑**

Okou 提供单一 Streamable HTTP MCP 端点（https://okou.ai/mcp），让 Codex、Claude Code、Antigravity 等任意 MCP 客户端通过一个 URL 访问三类资源：本机（Rust 编写的 okou-node，E2E 加密 QUIC/Iroh 隧道，提供远程终端/桌面/文件/浏览器）、6,000+ SaaS 连接器（动态搜索按需调用，避免全部工具 schema 占用上下文）、免费 4C/8G 云电脑（支持定时任务）。面向开发者与 agent 用户，安全机制包括人工审批链接、短生命周期 scoped permit、服务端注入 OAuth 凭据。MIT 开源，含 API、平台前端、桌面与移动端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 MCP 端点接入本机、SaaS 与云电脑
- okou-node 走 E2E 加密 QUIC/Iroh 隧道，免 SSH 端口转发
- 6,000+ 连接器按需搜索调用（connector_search/request），减少上下文占用
- 敏感操作返回审批链接，凭据服务端注入不暴露给 agent

## 适用场景

- 让 Claude Code/Codex 在我的电脑上执行终端、文件操作
- 通过 agent 调用 GitHub/Slack/Notion 等 SaaS 而无需逐个配置 MCP 服务器
- 把定时任务放到免费云电脑上持续运行

## 场景标签

 · 领域:AI 生态/MCP 基础设施

## 证据(README 行号)

> L15:  Give Codex , Claude Code , Antigravity , or any MCP client secure access to
> L83: - **Dynamic discovery**: your agent searches the catalog (`connector_search`) and invokes only the APIs it needs (`
> L110: - **MIT open source**: audit the MCP gateway, `okou-node`, runner, and platform directly in this repository. Read 

## 星数曲线

```mermaid
xychart-beta
    title "okou-ai/okou 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 1162 --> 1173
    line [1163, 1165, 1166, 1165, 1167, 1168, 1169, 1170, 1171, 1172, 1172]
```

2026-12-03 1,163 → 2027-01-02 1,172（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `72caad154d0c` · [字段定义](../../DATASET.md)*

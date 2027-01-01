# okou-ai/okou

⭐ 1,172 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/okou-ai/okou) · [官网](https://www.okou.ai/mcp) · 组织维护

**给 MCP agent 提供设备、应用与云电脑统一接入的 MCP 网关**

Okou 通过单一 Streamable HTTP MCP 端点（https://okou.ai/mcp）向 Codex、Claude Code、Antigravity 等 MCP 客户端提供三类连接：用户自有 Mac/Linux 设备（经 okou-node 建立端到端加密 QUIC/Iroh 隧道，支持远程终端/桌面/文件/浏览器）、6,000+ SaaS 连接器（动态搜索目录、按需调用、统一 OAuth）、免费 4C/8G 云电脑与定时任务。安全机制包括人工审批、短时效许可与服务端代理 OAuth。MIT 开源，含 API、平台、Rust 节点、云 runner 及桌面/移动端。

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

- 单一 MCP 端点接入自有设备、6,000+ 连接器与云电脑
- okou-node 经端到端加密 QUIC/Iroh 隧道连接设备，免费不限设备数
- 连接器动态发现：agent 搜索目录后仅调用所需 API，减少上下文占用
- 设备访问与连接器授权需人工审批，凭据由服务端代理注入

## 适用场景

- 让编码 agent 安全操作我自己的 Mac/Linux 机器
- 一个 MCP 接入 GitHub/Slack/Notion 等 SaaS 而不逐个配置
- 关机后把任务放到免费云电脑上继续定时运行

## 场景标签

 · 领域:AI 开发基础设施/MCP 网关

## 证据(README 行号)

> L16:  your computers , 6,000+ apps , and cloud computers through a single URL: <code>https://okou.ai/mcp</code>.
> L24: Any Agent. One MCP. Connect everything. Okou MCP architecture connecting Codex, Claude Code, Antigravity, and any M
> L110: - **MIT open source**: audit the MCP gateway, `okou-node`, runner, and platform directly in this repository. Read 

## 星数曲线

```mermaid
xychart-beta
    title "okou-ai/okou 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-28", "2027-01-01"]
    y-axis "stars" 1161 --> 1173
    line [1162, 1163, 1165, 1166, 1165, 1167, 1168, 1169, 1170, 1171, 1172, 1172]
```

2026-12-02 1,162 → 2027-01-01 1,172（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6ce1eebaa77b` · [字段定义](../../DATASET.md)*

# Roshu18/bearstrike-ai

⭐ 16 · Python · MIT · 推送 2026-04-02 · [GitHub](https://github.com/Roshu18/bearstrike-ai) · 个人维护

**面向渗透测试与 bug bounty 的 MCP 安全工作台**

以 MCP 服务器为核心的渗透测试控制台，通过 queue-first 执行、请求去重与响应缓存降低扫描噪音与 token 消耗，内置 150+ 安全工具档案（侦察/Web/利用/云/取证等类别），提供 Flask 仪表盘管理目标、异步任务与规划面板。支持 stdio/sse 两种传输，可接入 Claude Desktop、Cursor、VS Code 等 MCP 客户端；README 建议 Linux/WSL 环境以获得完整工具兼容性，按 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP-first 架构，支持 stdio 与 sse 两种传输接入多种客户端
- 150+ 安全工具档案，按 Recon/Web/Exploit/Cloud 等类别组织
- queue-first 执行、请求去重与缓存 TTL 配置降低重复扫描
- skills/ 目录下的规划、侦察、报告等 playbook 模块

## 适用场景

- 为授权范围内的 bug bounty 项目编排低噪音扫描流程
- 通过 Claude Desktop/Cursor 等 MCP 客户端调用渗透测试工具
- 用仪表盘集中管理异步扫描任务与输出时间线

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: ### High-Signal Pentesting Console (MCP-First, Model-Agnostic)
> L46:     U["User / MCP Client"] --> M["BearStrike MCP Server"]
> L39: - Model/client-agnostic MCP compatibility (Claude Desktop, VS Code, Cursor, more).

## 星数曲线

```mermaid
xychart-beta
    title "Roshu18/bearstrike-ai 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 11 --> 17
    line [12, 13, 14, 15, 16, 16]
```

2026-12-10 12 → 2026-12-24 16（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e2191ce15b10` · [字段定义](../../DATASET.md)*

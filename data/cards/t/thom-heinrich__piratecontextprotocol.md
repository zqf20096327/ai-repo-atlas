# thom-heinrich/piratecontextprotocol

⭐ 2,078 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/thom-heinrich/piratecontextprotocol) · [官网](https://pcp.cx/) · 个人维护

**给免费网页聊天机器人接入本机数据与操作的开源链接协议及桌面应用**

包含两部分：PCP 开源协议与 Freebotter 桌面应用（macOS/Windows/Linux）。协议通过普通 HTTPS 链接将 AI agent 连到用户自己的应用、API 或服务器，聊天端无需插件或 API key；首页用 NEXT/HELP 等超媒体动作描述可用数据与操作，服务器在每次请求时校验权限，链接可随时撤销。桌面应用提供 Memory、Projects、Computer use、FileShare 等功能，支持 Docker 与源码安装，含参考服务器与 MCP 映射编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 HTTPS 链接接入，聊天端无需插件或 API key，免费账号甚至访客模式可用
- 每次请求服务端校验权限，链接可随时撤销
- 支持 MCP 结果映射与 MCP 中继（提案）
- 原子本地批次写入、dry run、版本检查与回执

## 适用场景

- 让网页聊天机器人读取本机文件、内存笔记并执行命令
- 把自有 API/服务器数据以受控链接暴露给 AI agent
- 在多个网页聊天之间通过临时只读链接交接记录

## 场景标签

`GUI 自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L63: PCP is the open protocol behind Freebotter. You can use it to connect an AI agent to your own app, API or server th
> L142: **PCP** is for application owners who want to share access with a web-enabled agent. **Model Context Protocol (MCP

## 星数曲线

```mermaid
xychart-beta
    title "thom-heinrich/piratecontextprotocol 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 306 --> 2239
    line [467, 753, 887, 1050, 1161, 1932, 2078]
```

2026-12-24 467 → 2026-12-31 2,078（+1,611）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1c84b53d7195` · [字段定义](../../DATASET.md)*

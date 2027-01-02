# thom-heinrich/piratecontextprotocol

⭐ 2,252 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/thom-heinrich/piratecontextprotocol) · [官网](https://pcp.cx/) · 个人维护

**用 HTTPS 链接把聊天机器人连接到你可控数据与操作的开源协议**

Pirate Context Protocol 是一个开源协议及参考服务器，通过普通 HTTPS 链接把 AI agent 连接到用户自己的应用、API 或服务器，聊天侧无需插件或 API key。首页展示可用数据与操作，服务器在每次请求时校验权限，agent 跟随 NEXT/HELP 动作构建请求，链接可随时撤销。配套 Freebotter 桌面应用提供 Memory、Projects、FileShare、Computer use（终端/屏幕共享）等共享功能；支持与 MCP 互操作，可编辑 MCP 服务器映射。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 HTTPS 链接连接 agent 与自有应用，聊天侧无需插件或 API key
- 服务器在每次调用时校验权限，链接可随时撤销
- 提供 pcp cockpit 仪表盘管理应用、创建 agent 链接与访问控制
- 支持 MCP 服务器字段映射与 PCP/MCP 对接

## 适用场景

- 让网页聊天机器人读取我电脑上的文件、记忆和项目笔记
- 把自有 API 的数据通过可撤销链接分享给 AI agent
- 在多个网页聊天之间通过只读链接交接已验证的记录

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L63: PCP is the open protocol behind Freebotter. You can use it to connect an AI agent to your own app, API or server th
> L142: **PCP** is for application owners who want to share access with a web-enabled agent. **Model Context Protocol (MCP
> L100: Freebotter is the desktop app for PCP. Choose **Memory → Share memory** to give a trusted chat temporary read and 

## 星数曲线

```mermaid
xychart-beta
    title "thom-heinrich/piratecontextprotocol 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 298 --> 2331
    line [467, 753, 887, 1050, 1161, 1932, 2078, 2162, 2162]
```

2026-12-24 467 → 2027-01-02 2,162（+1,695）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `54df62e48835` · [字段定义](../../DATASET.md)*

# thom-heinrich/piratecontextprotocol

⭐ 467 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/thom-heinrich/piratecontextprotocol) · [官网](https://pcp.cx/) · 个人维护

**开发者通过 HTTPS 链接让 AI agent 访问自己应用的开放协议**

Pirate Context Protocol 是一个开放协议及 Python 参考服务器：应用所有者生成带权限范围的 HTTPS 链接，agent 通过 GET 请求读取状态并跟随 NEXT/HELP 动作发起后续调用，服务器在每次调用时校验授权，链接可随时撤销。配套 cockpit 仪表盘管理应用、创建链接，支持连接 MCP 服务器、共享本地文件、接入自定义 JSON API。限制：使用 GET 执行写操作与 HTTP 安全方法语义冲突，URL 默认上限 2,000 字节。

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

- 通过普通 HTTPS 链接让 AI agent 读取或修改数据，无需插件/SDK
- 链接权限由所有者定义，可随时撤销，服务器每次调用校验授权
- cockpit 仪表盘管理应用与链接，支持 MCP、文件共享、自定义 API 三类接入
- 实现 Liberation Protocol LP-01/LP-02 的节点间发现与只读联邦

## 适用场景

- 向网页版 AI agent 分享自己应用的受限读写权限
- 把 MCP 工具结果以链接形式共享给任意 web agent
- 通过仪表盘集中管理 agent 链接与访问控制

## 场景标签

 · 领域:LLM 基础设施/agent 协议

## 证据(README 行号)

> L10: **Pirate Context Protocol (PCP)** is an open protocol that lets AI agents use applications through ordinary HTTPS l
> L72: **PCP** is for application owners who want to share access with a web-enabled agent. **Model Context Protocol (MCP)


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bde97ee39d03` · [字段定义](../../DATASET.md)*

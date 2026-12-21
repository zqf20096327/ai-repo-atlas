# bitbytelabio/raijin

⭐ 5 · Rust · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/bitbytelabio/raijin) · 组织维护

**给 AI agent 操作 Burp Suite 的 MCP 服务器扩展**

运行在 Burp Suite 内的扩展与配套 CLI：内置 MCP 服务器将约 45 个工具、200+ 操作暴露给 agent，覆盖 Proxy、Scanner、Intruder、Collaborator、WebSocket、cookie、scope 等面；另合并 Turbo 脚本引擎，支持 single-packet 竞态、HTTP/2 与 HTTP/3、请求走私探测，并内置 JWT、GraphQL、参数挖掘、访问控制检查等工具包与九个技能手册。需 Burp 2026.2+ 与 Java 25，Professional 版才能用 HTTP/3 与 AUTO 引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 45 个 MCP 工具覆盖 200+ Burp 操作，按 action 参数归组
- Turbo 引擎支持 single-packet 竞态、HTTP/2、HTTP/3 与请求走私探测
- 内置 JWT、GraphQL、Param Miner 式参数挖掘、Autorize 式越权检查工具包
- raijin CLI 以 stdio 提供 MCP 服务，并托管九个内置技能手册

## 适用场景

- 让 Claude 等 agent 通过 MCP 自动执行 Burp 扫描与代理历史分析
- 编写 Turbo 脚本测试竞态条件与 HTTP/2 走私
- 在代理流量中后台重放低权限身份做越权核查

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **One Burp Suite extension that gives AI agents hands.**
> L5: An MCP server that runs inside Burp Suite, merged with the **Turbo** scripting engine
> L88: Agents connect to `raijin mcp`, the CLI's stdio MCP server. The extension serves no MCP endpoint of its own: the CL

## 星数曲线

```mermaid
xychart-beta
    title "bitbytelabio/raijin 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-11-30 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `384d146a2d71` · [字段定义](../../DATASET.md)*

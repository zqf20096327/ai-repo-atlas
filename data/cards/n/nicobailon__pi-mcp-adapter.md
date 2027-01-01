# nicobailon/pi-mcp-adapter

⭐ 1,691 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/nicobailon/pi-mcp-adapter) · 个人维护

**给 Pi 编码代理的 MCP 适配器，按需加载服务器省上下文**

为 Pi 编码代理提供的 MCP 适配器扩展：以单个代理工具替代逐个加载的 MCP 工具定义，降低上下文占用；服务器默认惰性启动、空闲 10 分钟后停止，支持按语义排序的工具搜索、长结果抽取、OAuth 凭据存入系统钥匙串、后台任务运行与交互式 UI。安装时会关闭 Pi 内置 MCP 扩展，提供 /mcp-adapter setup 导入其他客户端配置。通过 pi install npm 安装，安装后需重启 Pi。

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

- 单代理工具替代数百工具定义，服务器按需启动、空闲 10 分钟自动停止
- 工具搜索支持按语义排序，长结果可用 extract 只返回指定字段
- OAuth 令牌默认存入操作系统钥匙串
- /mcp-adapter setup 可导入 Cursor、Claude Code、Codex、VS Code 的已有配置

## 适用场景

- 在 Pi 里接入多个 MCP 服务器但不占用上下文窗口
- 把 Cursor/Claude Code 里配置好的服务器迁移到 Pi
- 让长时间运行的 MCP 工具在后台执行而不阻塞代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Use MCP servers with Pi without burning your context window.
> L21: But the MCP ecosystem has useful stuff - databases, browsers, APIs. This adapter gives you access without the bloat
> L27: - **Install many servers without paying for idle ones.** The built-in starts every enabled server in every Pi sessi

## 星数曲线

```mermaid
xychart-beta
    title "nicobailon/pi-mcp-adapter 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1669 --> 1693
    line [1671, 1672, 1673, 1672, 1674, 1675, 1676, 1673, 1676, 1677, 1679, 1682, 1683, 1685, 1687, 1688, 1691, 1691]
```

2026-12-03 1,671 → 2027-01-01 1,691（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `edca9e754937` · [字段定义](../../DATASET.md)*

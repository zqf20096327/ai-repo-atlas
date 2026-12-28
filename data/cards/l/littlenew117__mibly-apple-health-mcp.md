# littlenew117/mibly-apple-health-mcp

⭐ 17 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/littlenew117/mibly-apple-health-mcp) · [官网](https://mibly.app) · 个人维护 · 中文 README

**把 Apple Health 数据接入 MCP 兼容 AI 代理的本地接收服务器**

开源 MCP 服务器（接收端）：配合 Mibly iPhone 应用读取 HealthKit 数据（睡眠、步数、心率、HRV、锻炼等），在本地以 AES-256-GCM 加密存储，通过 HTTP 暴露 MCP 接口供代理读取，保留 365 天历史。README 说明仅本地模式（无遥测、无出站请求），传输为明文 HTTP、限于局域网使用；需 Node.js 18+，官方推荐路径是从应用复制设置提示由代理自动安装，本仓库为可审查的参考实现。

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

- 通过 MCP HTTP 或 stdio 接口向 AI 代理提供 Apple Health 数据
- 本地加密存储（AES-256-GCM），无出站网络请求、无遥测
- 配对令牌鉴权，所有路由要求 Bearer 令牌
- 提供 macOS launchd 与 Linux systemd 开机自启配置

## 适用场景

- 让 Claude Code、Cursor 等编码代理读取并分析我的健康数据
- 在家庭局域网内自托管同步 iPhone 健康数据
- 审查接收端源码确认数据流向后再启用

## 场景标签

 · 领域:健康数据/量化自我工具

## 证据(README 行号)

> L17: An open-source **Apple Health MCP server** for your Personal Agent: bring your Apple Health (HealthKit) data — slee
> L78: Connect an MCP client over HTTP to `http://<ip>:7345/mcp` with the header `Authorization: Bearer <token>`. For agen
> L21: **Local mode: your data never touches Mibly's servers.** No account, no cloud, no telemetry. It is stored encrypted

## 星数曲线

```mermaid
xychart-beta
    title "littlenew117/mibly-apple-health-mcp 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-10", "2026-12-28"]
    y-axis "stars" 3 --> 18
    line [4, 16, 17, 17]
```

2026-11-26 4 → 2026-12-28 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `12bbf8fe3c02` · [字段定义](../../DATASET.md)*

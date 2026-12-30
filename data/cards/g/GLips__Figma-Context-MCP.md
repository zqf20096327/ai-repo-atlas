# GLips/Figma-Context-MCP

⭐ 16,512 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/GLips/Figma-Context-MCP) · [官网](https://www.framelink.ai/) · 组织维护

**给 AI 编码代理提供 Figma 布局信息的 MCP 服务器**

以 Model Context Protocol 服务器形式运行，让 Cursor 等 AI 编码工具读取用户 Figma 文件、frame 或 group 的元数据。在返回 Figma API 响应前，对内容做简化与转译，只保留与模型相关的布局和样式信息，以减少上下文量。通过在 MCP 客户端配置文件中添加 mcpServers 条目启用，需自建 Figma API access token，token 可置于 env 或 --figma-api-key 参数。MIT 许可，TypeScript 实现，提供演示视频与文档站点。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 2.2 天,年发版 14,30 位贡献者
- 涨星:近 1 天 **+7**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 作为 MCP 服务器向 Cursor 等 AI 编码客户端提供 Figma 数据
- 响应前简化与转译，仅保留最相关的布局与样式信息
- token 支持环境变量或 --figma-api-key 参数两种传递方式

## 适用场景

- 在 Cursor 中粘贴 Figma 链接并要求实现对应设计
- 让编码代理按设计稿元数据生成 UI 代码

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L23: Give Cursor and other AI-powered coding tools access to your Figma files with this Model Context Protocol server.
> L42: This MCP server is specifically designed for use with Cursor. Before responding with context from the Figma API, it
> L50: The `figma-developer-mcp` server can be configured by adding the following to your configuration file.

## 星数曲线

```mermaid
xychart-beta
    title "GLips/Figma-Context-MCP 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 16319 --> 16529
    line [16336, 16349, 16360, 16375, 16385, 16387, 16393, 16405, 16421, 16427, 16433, 16435, 16442, 16441, 16446, 16457, 16458, 16461, 16464, 16470, 16475, 16477, 16483, 16488, 16494, 16498, 16512]
```

2026-12-01 16,336 → 2026-12-30 16,512（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `09b6ba184133` · [字段定义](../../DATASET.md)*

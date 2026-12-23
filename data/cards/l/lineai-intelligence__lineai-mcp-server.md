# lineai-intelligence/lineai-mcp-server

⭐ 37 · Python · MPL-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/lineai-intelligence/lineai-mcp-server) · [官网](https://codelogic.com/) · 组织维护

**向 AI 编程助手暴露 Lineai 依赖数据的 MCP 服务器**

以 MCP 服务器形式运行，为 AI 编程助手提供八个工具：两个影响分析工具（方法影响、代码-数据库实体影响）与六个基于 Lineai 图 HTTP API 的工具（能力发现、节点搜索、有界依赖遍历、路径解释、变更范围核验、所有者解析）。服务器通过会话认证访问 Lineai 的 `/api/...` 端点，带 token 与结果缓存 TTL 配置，结果可为 partial 状态并附说明。运行依赖 Astral UV，需配置 Lineai 服务器地址与账号凭据。支持 Java、JavaScript、TypeScript 与 C# .NET 代码库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八个 MCP 工具：影响分析 + 图查询（搜索/遍历/路径/所有者）
- 有界图遍历（depth 默认 3，最大 10），partial 结果明确标注
- token 与多级结果缓存，TTL 可经环境变量调节
- 提供 VS Code / Claude Desktop / Windsurf / Cursor 四种客户端配置指引

## 适用场景

- 在 IDE 的 AI 助手中查询改代码的上游/下游影响范围
- 分析代码方法与数据库表/列之间的相互影响
- 用图搜索定位类的归属与最短依赖路径

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: An MCP Server to utilize Lineai's rich software dependency data in your AI programming assistant.
> L18: The server implements **eight** tools: two impact tools plus six **graph** tools backed by the Lineai graph HTTP AP

## 星数曲线

```mermaid
xychart-beta
    title "lineai-intelligence/lineai-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-24 37 → 2026-12-23 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7bcc1a5dee43` · [字段定义](../../DATASET.md)*

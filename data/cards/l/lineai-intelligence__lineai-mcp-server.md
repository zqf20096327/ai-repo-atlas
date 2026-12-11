# lineai-intelligence/lineai-mcp-server

⭐ 37 · Python · MPL-2.0 · 推送 2026-10-26 · [GitHub](https://github.com/lineai-intelligence/lineai-mcp-server) · [官网](https://codelogic.com/) · 组织维护

**把 Lineai 软件依赖数据接入 AI 编程助手的 MCP 服务器**

实现八个 MCP 工具的服务器：两个影响分析工具（方法影响、代码-数据库实体影响）加六个基于 Lineai 图 HTTP API 的图工具（节点搜索、依赖半径遍历、路径解释、变更范围校验、负责人解析、能力发现）。影响分析为有界上游遍历（默认深度 3、上限 10），结果带 ok/partial 状态标注。通过 uvx 运行，提供 VS Code（Copilot agent 模式）、Claude Desktop、Windsurf、Cursor 四种客户端的配置说明与助手指令模板；需配置 Lineai 服务器地址与账号凭据，仅支持 Java、JavaScript、TypeScript 与 C#/.NET 代码库。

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

- 八个 MCP 工具：代码/数据库影响分析 + 六个图 API 工具
- 影响分析为有界遍历，输出 ok/partial 完整性标注与截断标记
- 提供 VS Code、Claude Desktop、Windsurf、Cursor 四种 IDE 的配置说明
- 多级缓存 TTL、请求/连接超时可经环境变量调优

## 适用场景

- 修改既有方法前查询其上游影响范围
- 分析代码变更与数据库实体间的影响关系
- 在 IDE 中按节点搜索依赖图并解释两节点间路径

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An MCP Server to utilize Lineai's rich software dependency data in your AI programming assistant.
> L18: The server implements **eight** tools: two impact tools plus six **graph** tools backed by the Lineai graph HTTP AP
> L31: These call `POST` / `GET` endpoints under `/api/ai-retrieval/graph/` on the same host as `LINEAI_SERVER_HOST`, usin

## 星数曲线

```mermaid
xychart-beta
    title "lineai-intelligence/lineai-mcp-server 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-11-12 37 → 2026-12-11 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `309db0b71c63` · [字段定义](../../DATASET.md)*

# trustabl/trustabl-cursor

⭐ 30 · JavaScript · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/trustabl/trustabl-cursor) · [官网](https://trustabl.ai) · 组织维护

**为 Cursor 用户提供 AI 代理代码可靠性扫描的 MCP 服务器**

以 Cursor 插件或通用 stdio MCP 服务器形式发布的静态可靠性/安全扫描工具：用户在聊天中请求扫描，代理调用 trustabl_scan 工具，清点仓库中的代理、工具与 MCP 服务器，按严重度标记风险模式，给出生产就绪评分，并生成 SARIF 2.1.0、JSON 与文本三种报告文件。可识别 Claude Agent SDK、OpenAI Agents SDK、LangChain 等框架代码。扫描引擎二进制在首次扫描时下载并经 sha256 校验，版本默认固定；许可证为专有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 工具让 Cursor 代理直接调用静态扫描并解读结果
- 输出 SARIF 2.1.0、JSON 与文本三种格式的报告文件
- 识别 Claude Agent SDK、OpenAI Agents SDK、Google ADK、LangChain、CrewAI 等代理框架
- 扫描引擎下载经 sha256 校验，版本默认固定于 v0.1.19

## 适用场景

- 让 Cursor 代理扫描代理代码仓库并汇总高严重度问题
- 基于结构化扫描结果让代理跳转到代码并提议修复
- 在 Claude Code、Windsurf、VS Code 等 MCP 客户端中接入同一服务器

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: The plugin adds an **MCP server** whose tools the Cursor agent can call. Ask it to
> L8: servers, flags risky patterns with severities, scores production readiness, and
> L12: Detects Claude Agent SDK, OpenAI Agents SDK, Google ADK, LangChain, CrewAI,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-cursor 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `69c77de29ce7` · [字段定义](../../DATASET.md)*

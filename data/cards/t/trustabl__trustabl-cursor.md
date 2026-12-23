# trustabl/trustabl-cursor

⭐ 30 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/trustabl/trustabl-cursor) · [官网](https://trustabl.ai) · 组织维护

**Cursor 用的 AI Agent 代码可靠性扫描 MCP 服务器**

以 MCP 服务器形式接入 Cursor 的静态扫描插件：用户在对话中请求扫描后，agent 调用 trustabl_scan 工具，盘点仓库中的 agents、tools 与 MCP servers，按严重级别标记风险模式、输出生产就绪评分，并生成 SARIF 2.1.0、JSON 与文本报告三种文件。扫描器二进制按版本 pin 下载并做 sha256 校验，校验失败即中止。提供插件目录安装、本地插件文件夹与裸 MCP 服务器三种接入方式，兼容任意 stdio MCP 客户端。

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

- 通过 MCP 工具 trustabl_scan / trustabl_last_findings 提供扫描
- 输出 SARIF 2.1.0、JSON 与文本三种格式报告
- 检测 Claude Agent SDK、OpenAI Agents SDK、Google ADK、LangChain、CrewAI、AutoGen 等框架代码
- 下载二进制经 sha256 校验，版本 pin 可配置

## 适用场景

- 在 Cursor 中扫描 AI Agent 代码仓库的可靠性问题
- 让 agent 根据结构化发现结果直接定位并修复代码
- 将扫描报告粘贴到工单或用 SARIF 查看器在代码中内联查看

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: The plugin adds an **MCP server** whose tools the Cursor agent can call. Ask it to
> L12: Detects Claude Agent SDK, OpenAI Agents SDK, Google ADK, LangChain, CrewAI,

## 星数曲线

```mermaid
xychart-beta
    title "trustabl/trustabl-cursor 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-24 30 → 2026-12-23 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9a63686c6290` · [字段定义](../../DATASET.md)*

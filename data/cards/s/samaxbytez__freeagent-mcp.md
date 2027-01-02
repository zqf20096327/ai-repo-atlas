# samaxbytez/freeagent-mcp

⭐ 12 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/samaxbytez/freeagent-mcp) · 个人维护

**给 MCP 客户端接入 FreeAgent 会计 API 的本地服务器（85 个工具）**

一个运行在本机的 MCP 服务器，通过 stdio 被 Claude、Codex、Cursor、VS Code、Gemini CLI 等 MCP 客户端启动，向其提供 85 个 FreeAgent 会计 API 工具，覆盖发票、账单、费用、联系人、项目、计时、银行交易与财务报表等区域。安全机制包括：面向提示注入的防御假设、敏感工具默认关闭（需环境变量开启）、每个工具标注读/写/删除、附件限定单一目录。依赖 Node.js 24+ 与 OAuth2 凭据，支持沙箱与只读模式。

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

- 85 个工具覆盖 FreeAgent 发票、费用、账单、银行与报表等 13 个区域
- 敏感工具默认关闭，需 FREEAGENT_ENABLE_SENSITIVE_TOOLS 显式开启
- 针对外部文本提示注入的防御设计与只读附件目录限制
- 支持 FreeAgent 沙箱环境与只读注册模式

## 适用场景

- 让 Claude Desktop 直接查询和创建 FreeAgent 发票与账单
- 在 IDE 的 AI 助手里查看损益表、资产负债表等会计报表
- 用自然语言列出逾期发票、管理项目计时

## 场景标签

 · 领域:财务软件集成/MCP 基础设施

## 证据(README 行号)

> L9: An MCP server that gives Claude, Codex, Cursor,
> L11: FreeAgent accounting API: 85 tools for
> L26: Claude, Codex, Cursor, VS Code, … ──stdio──▶ freeagent-mcp-server (Node.js, on your machine)

## 星数曲线

```mermaid
xychart-beta
    title "samaxbytez/freeagent-mcp 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-16 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fb15e5492d4f` · [字段定义](../../DATASET.md)*

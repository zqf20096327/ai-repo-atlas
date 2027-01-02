# Kentucky-ai/opentakeoff

⭐ 1,262 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/Kentucky-ai/opentakeoff) · [官网](https://kentucky-ai.com) · 组织维护

**给建筑投标人的本地算量、估价与投标桌面软件，含 AI 读图**

运行在用户本机的建筑算量（takeoff）、估价与投标软件：测量图纸上的墙、门、窗、机电等工程量，套用价目表、人工费率与加成规则生成估价，并输出 XLSX/PDF 投标书、提案与 RFI。AI 功能包括：从 Kentucky AI 市场添加读图模型（结果以建议形式落笔，需用户确认保留）、引用图纸出处的 Assistant，以及通过 MCP 服务器让 Claude Code、Cursor 等外部 AI agent 调用全部 188 个 Assistant 工具。免费部分覆盖手动测量与估价投标全流程；Plan Indexer、模型市场、团队协作等按量计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机运行的手动测量、估价与投标工具链，免费部分无需账户
- 市场模型读图：查找结果以建议落笔，未确认不计数
- MCP 服务器（npx opentakeoff-mcp）将 188 个工具开放给任意 MCP 客户端，用用户自己的 AI 订阅
- 门查找器开源免费，从图纸线稿读取门

## 适用场景

- 对公开标书图纸做电气、地板、暖通、框架等多专业算量
- 从测量量直接生成估价、投标表与提案，无需重录数据
- 让自有 AI agent 通过 MCP 在图纸上下标并提交人工审核

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L30: A **takeoff** is the measuring every construction bid starts with: how much wall, how much floor, how many doors an
> L129: OpenTakeoff's MCP server connects **Claude Code, Codex, Cursor, Claude Desktop, ChatGPT** or any MCP client to the
> L162: **🔒 Yours, on your machine**

## 星数曲线

```mermaid
xychart-beta
    title "Kentucky-ai/opentakeoff 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 951 --> 1290
    line [979, 992, 1000, 1011, 1041, 1066, 1096, 1112, 1127, 1137, 1147, 1163, 1171, 1177, 1184, 1188, 1191, 1197, 1202, 1208, 1212, 1213, 1217, 1225, 1257, 1262, 1262]
```

2026-12-03 979 → 2027-01-02 1,262（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `eed65d4ddc93` · [字段定义](../../DATASET.md)*

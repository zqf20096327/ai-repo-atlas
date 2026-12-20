# OutSystems/outsystems11-mcp

⭐ 45 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/OutSystems/outsystems11-mcp) · 组织维护

**让编码 agent 通过 MCP 操作 OutSystems 11 应用的技能与服务端**

OutSystems 官方发布的 SKILL.md 技能与配置集合，配合内嵌于 Service Studio（11.55.91+）的本地 MCP 服务器，使 Claude Code、GitHub Copilot、Cursor、Kiro、Codex CLI 等 MCP 兼容编码 agent 能通过 OutSystems Model API 读取并演化 O11 应用模块。读能力为 GA（数据模型、界面、动作、查询等工具），写能力为 Beta（模型写入、OML 合并/发布），所有写入默认经 Service Studio 的 Compare-and-Merge 窗口审核。提供各平台的安装脚本与多 agent 配置样例。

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

- MCP 服务器内嵌于 Service Studio，本地运行，数据不出环境
- 读工具 GA（getDataModel/getScreen/runQuery 等），写工具 Beta 且默认经 Compare-and-Merge 审核
- 提供 SKILL.md 技能与多 agent（Copilot/Kiro/Codex/Cursor 等）的安装与 MCP 配置样例
- MCP contract 版本机制支持服务端与技能版本对齐

## 适用场景

- 让编码 agent 解读现有 OutSystems 11 模块的结构与依赖并生成文档
- 通过 agent 做有审核的模型变更（新增实体、界面、动作）
- 扫描模块中的死代码、测试覆盖缺口与安全/性能风险

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: OutSystems 11 is the stable, trusted foundation your core operations run on. The OutSystems 11 MCP lets you moderniz
> L20: |**Tool**|A local MCP server, embedded in Service Studio (11.55.91 and later) — the entry point for your agent.|
> L51: This repo distributes the OutSystems 11 MCP skill — it teaches your agent how to read and evolve the OutSystems 11 

## 星数曲线

```mermaid
xychart-beta
    title "OutSystems/outsystems11-mcp 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 33 --> 46
    line [34, 36, 37, 38, 40, 42, 44, 45, 45]
```

2026-11-21 34 → 2026-12-20 45（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `080878758421` · [字段定义](../../DATASET.md)*

# OutSystems/outsystems11-mcp

⭐ 40 · C# · MIT · 推送 2026-12-05 · [GitHub](https://github.com/OutSystems/outsystems11-mcp) · 组织维护

**让编码 Agent 读写 OutSystems 11 应用的 MCP 技能包**

本仓库分发 OutSystems 11 MCP 技能（SKILL.md + 参考文档 + 示例），配合嵌入 Service Studio（11.55.91+）的本地 MCP 服务器，使 Claude Code 等 MCP 兼容编码 Agent 能读取并演进 O11 应用模型。读取/分析能力为 GA，模型写入（新实体、界面、动作及 oml 合并/发布）为 Beta，所有写入默认经 Service Studio 的 Compare-and-Merge 窗口人工审核。安装方式为 git clone 后运行平台对应脚本，脚本仅自动安装到 Claude Code，其他 Agent 需按指南手动复制。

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

- 嵌入 Service Studio 的本地 MCP 服务器（默认端口 41820），数据不出本地环境
- 读取工具 GA（getDataModel、getScreen、runQuery 等），写入工具 Beta 且默认经人工审核
- 同一技能支持 Claude Code、Copilot、Kiro、Cursor、Codex CLI 等多工具
- 通过 MCP 契约号机制处理 Service Studio 版本与技能版本匹配

## 适用场景

- 让编码 Agent 解释模块结构与依赖关系
- 为 Service Studio 中打开的模块生成上手文档与流程说明
- 通过 Model API 写入以受控方式演进既有 O11 应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: - **Open and neutral** — works with any MCP-compatible coding agent. Optimized today for Claude Code, with GitHub C
> L51: This repo distributes the OutSystems 11 MCP skill — it teaches your agent how to read and evolve the OutSystems 11 
> L20: |**Tool**|A local MCP server, embedded in Service Studio (11.55.91 and later) — the entry point for your agent.|

## 星数曲线

```mermaid
xychart-beta
    title "OutSystems/outsystems11-mcp 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-03", "2026-12-07"]
    y-axis "stars" 24 --> 41
    line [25, 31, 32, 33, 34, 36, 37, 38, 40, 40]
```

2026-11-07 25 → 2026-12-07 40（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f23015e97895` · [字段定义](../../DATASET.md)*

# OutSystems/outsystems11-mcp

⭐ 48 · C# · MIT · 推送 2026-12-30 · [GitHub](https://github.com/OutSystems/outsystems11-mcp) · 组织维护

**让编码 Agent 读取与演进 OutSystems 11 应用的 MCP 技能**

由 OutSystems 发布的 SKILL.md 技能与配套仓库，配合嵌入 Service Studio（11.55.91+）的本地 MCP 服务器使用，使编码 Agent 通过 OutSystems Model API 读取并写入 O11 应用模型。读取类工具为 GA，写入类工具为 Beta，所有变更经 Service Studio 的 Compare-and-Merge 窗口评审。全部在本地环境运行，含 air-gapped 部署。安装脚本仅面向 Claude Code，其他 Agent 需按各自指南手动复制。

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

- 读取工具 GA（getDataModel/getScreen/searchApps 等），写入工具 Beta
- 变更经 Service Studio Compare-and-Merge 窗口评审后才生效
- 本地运行，支持 on-premises 与 air-gapped 部署
- 同一技能适配 Claude Code、Copilot、Cursor、Kiro、Codex CLI、Antigravity

## 适用场景

- 让 Agent 解读现有 O11 模块结构与依赖关系
- 为模块生成 onboarding 文档与流程说明
- 通过 Agent 做死代码与测试覆盖缺口排查
- 以受控写入方式新增实体、界面和动作

## 场景标签

 · 领域:开发者工具/低代码平台集成

## 证据(README 行号)

> L3: **Maintain and evolve your OutSystems 11 estate with any coding agent — governed by the O11 lifecycle.**
> L20: |**Tool**|A local MCP server, embedded in Service Studio (11.55.91 and later) — the entry point for your agent.|
> L22: |**Reach**|Any MCP-compatible agent; optimized today for Claude Code, and packaged for GitHub Copilot (CLI and VS C

## 星数曲线

```mermaid
xychart-beta
    title "OutSystems/outsystems11-mcp 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 37 --> 49
    line [38, 40, 42, 44, 45, 47, 48]
```

2026-12-02 38 → 2027-01-01 48（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `04e8350318e1` · [字段定义](../../DATASET.md)*

# study8677/repobrain

⭐ 1,395 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/study8677/repobrain) · [官网](https://github.com/study8677/repobrain/blob/main/docs/en/AGENT_CONTEXT.md) · 个人维护 · 中文 README

**跨 IDE 的本地代码库知识引擎：为 AI 编码代理提供代码上下文**

以 Python CLI 形式提供的仓库知识引擎：索引 Git 提交构建本地知识库，提供六个核心命令——初始化编辑器指令、提交索引、上下文检索（含调用方影响分析）、模型生成带引用的解释、坑位记录与安装/配置体检。本地检索无需 API key、初始化或预建索引；模型问答需另行配置后端。通过原生插件、共享指令或 MCP 接入 Claude Code、Codex CLI、Cursor、Copilot 等多种宿主。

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

- 本地上下文检索无需 API key 与预建索引，返回文件路径与行号
- pitfall 机制记录症状与预防建议，从 Git 历史提取提示
- 支持 MCP 与多 IDE 接入（Claude Code/Codex 原生插件）

## 适用场景

- 让编码代理查询功能所在位置与调用链
- 跨编辑器复用同一项目的经验教训记录
- 带引用的代码库问答与影响面分析

## 场景标签

`RAG` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: Cross-IDE repository knowledge engine for grounded codebase Q&A.
> L64: |Claude Code, Codex CLI|Native plugins and slash commands|

## 星数曲线

```mermaid
xychart-beta
    title "study8677/repobrain 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1358 --> 1398
    line [1362, 1361, 1363, 1364, 1365, 1368, 1373, 1376, 1377, 1379, 1381, 1382, 1385, 1387, 1389, 1390, 1393, 1395, 1395]
```

2026-12-03 1,362 → 2027-01-02 1,395（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `405e48ad4fc7` · [字段定义](../../DATASET.md)*

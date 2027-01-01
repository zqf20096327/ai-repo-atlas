# tt-a1i/archify

⭐ 116,269 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/tt-a1i/archify) · [官网](https://archify.si) · 个人维护 · 中文 README

**让 AI agent 把想法、文档或代码库生成为可交互可编辑的 HTML 图表**

Archify 以 Agent Skill 形式接入 Claude Code、Codex、Cursor 等编码代理，将想法、文档或仓库转为经校验的独立 HTML 图表，支持 10 种图型、8 种预设（含 4 种手绘风）、.excalidraw 与 .pptx 导出、Shift+E 离线直接编辑。另提供本地 stdio MCP Server（8 个确定性工具）、8 语言架构诊断（依赖环、耦合、热点）、故事视频与 PR walkthrough，以及 archify-action CI 防漂移。浏览器端提供零安装的 Mermaid 转换器。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 22,84 位贡献者
- 涨星:近 1 天 **+571**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 10 种图型生成与离线 Shift+E 直接编辑，输出独立 HTML
- 本地 stdio MCP Server 提供 8 个确定性工具（模板/校验/渲染/导出等）
- Architecture Diagnosis 依赖分析支持 JS/TS、Python、Java、Kotlin、Go、Rust、C/C++
- story video 导出 1080p WebM/MP4，archify-action 支持 fail-on-drift

## 适用场景

- 让 agent 读取仓库生成带来源引用的架构图
- 对仓库做架构诊断，找出依赖环与耦合热点
- 把 PR 变更标注到图表并导出讲解视频
- 把 Mermaid 图转为可编辑 HTML 而不上传数据

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9:  Describe an idea, doc, or repository to Claude Code, Codex, Cursor, or Devin, and Archify generates a validated, st
> L15:  Local stdio MCP Server: Run <code>node &lt;skill-dir&gt;/bin/archify.mjs mcp</code> (8 deterministic tools: <code>
> L97: Not every answer is one diagram. Ask your agent to answer as a page and Archify builds an **explainer**: the conclu

## 星数曲线

```mermaid
xychart-beta
    title "tt-a1i/archify 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 100946 --> 117662
    line [102339, 102851, 103359, 103644, 104469, 105618, 107000, 107610, 108101, 109122, 109766, 110636, 111120, 111815, 112115, 112331, 112670, 113006, 113362, 113664, 113883, 114070, 114355, 114614, 115370, 115866, 116269]
```

2026-12-03 102,339 → 2027-01-01 116,269（+13,930）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `71df384d2f13` · [字段定义](../../DATASET.md)*

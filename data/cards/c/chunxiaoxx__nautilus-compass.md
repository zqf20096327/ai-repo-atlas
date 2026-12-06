# chunxiaoxx/nautilus-compass

⭐ 1,152 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/chunxiaoxx/nautilus-compass) · [官网](https://compass.nautilus.social) · 组织维护 · 中文 README

**AI agent 的本地长期记忆与可靠性插件层**

以 MCP 服务器与 CLI 形式提供的 agent 基础设施：本地嵌入（BGE-m3）存储长期记忆，提供话语路由分块检索、BM25+稠密混合召回、基于失败模式锚集的漂移检测，以及多 agent 共享文件时的隐式契约审计。支持 Claude Code/Desktop、Cursor、Cline、Continue.dev、Zed 等 MCP 客户端自动接入，另有 PyPI 包、云端托管网关与独立评判组件（NACRE judge、caliber-bench）。检索复现可在 CPU 运行，完整基准建议 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 BGE-m3 嵌入，摄入时无抽取 LLM、数据不出本机
- 话语路由分块检索 + BM25/稠密 RRF 混合召回
- 漂移检测：25 正例+35 负例锚集，p95 延迟 <50ms
- 跨 agent 隐式契约推导与假闭合审计

## 适用场景

- 给 Claude Code 等 MCP 客户端加跨会话长期记忆
- 多个 agent 共享文件时审计交接与闭合
- 在 agent 执行前检查提示词是否偏离规则
- 复现长记忆基准评测（提供一键脚本）

## 场景标签

`Agent 记忆` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **Open-source memory & reliability layer for AI agents.**
> L8: > Plugin for Claude Code / Desktop · Cline · Cursor · Continue.dev · Zed ·
> L138: |`nautilus-compass`|this repo — CLI, MCP server, A2A adapter, **assay judge toolkit** (3.3.0)|

## 星数曲线

```mermaid
xychart-beta
    title "chunxiaoxx/nautilus-compass 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1141 --> 1273
    line [1254, 1257, 1258, 1259, 1260, 1261, 1260, 1261, 1262, 1181, 1184, 1152]
```

2026-11-06 1,254 → 2026-12-06 1,152（-102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `1f1a41e4607b` · [字段定义](../../DATASET.md)*

# joranemla/codex

⭐ 63 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/joranemla/codex) · [官网](https://joranemla.github.io/codex/) · 个人维护

**Codex 技能清单扫描打分与任务 harness 模板生成 CLI**

面向 OpenAI Codex 编码 agent 的配套 CLI 工具：从打包的 CSV 构建技能清单并打分排序，生成任务 harness 模板，支持导出 JSON；无需 API key，本地通过 git clone 源码安装后以 `python -m codex scan` 运行，README 声明仅供教育用途。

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

- 技能清单构建与打分（bundled CSV 数据源）
- 任务 harness 模板生成器
- 导出 JSON
- 无需 API key 即可运行

## 适用场景

- 盘点本地 Codex 技能并查看打分排行
- 为任务生成 harness 模板
- 导出 JSON 格式的技能清单数据

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Codex toolkit: inspect Codex skills, build a task harness and track skill inventory from a bundled CSV.
> L38: **What is Codex?** — OpenAI's coding agent; this CLI inventories skills and harness configs.

## 星数曲线

```mermaid
xychart-beta
    title "joranemla/codex 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 67
    line [14, 63, 63]
```

2026-12-21 14 → 2026-12-25 63（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `2f651e536081` · [字段定义](../../DATASET.md)*

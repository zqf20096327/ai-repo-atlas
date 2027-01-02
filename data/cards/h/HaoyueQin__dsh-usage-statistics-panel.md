# HaoyueQin/dsh-usage-statistics-panel

⭐ 29 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/HaoyueQin/dsh-usage-statistics-panel) · 个人维护 · 中文 README

**DSH web 插件：Token 用量统计面板与热力图**

面向 DeepSeek Harness（DSH）宿主的 web 插件，在宿主界面以独立面板展示 Token 用量：提供按天/按小时趋势、52 周活跃热力图、缓存命中率曲线、按模型与按供应商的占比拆分。数据以观测方式从会话事件流与 llm/stream 事件采集，写入本地 storage-domain，支持历史回扫与统计重建。图表为手绘 SVG，不依赖图表库；安装依赖 DSH 宿主 >= 0.1.7-rc.1，数据自启用之日起累计，联网搜索用量无法采集。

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

- 52 周 GitHub 风格活跃热力图与按天/按小时 Token 趋势
- 按模型（前 10 名）与按供应商（前 5 名）双维度用量拆分
- 三处观测式数据来源（会话事件流、压缩摘要、标题流）与去重归因规则
- 手绘 SVG 图表，不依赖图表库，随 DSH 主题自适应

## 适用场景

- 在 DSH 中查看各时间段 Token 用量与缓存命中率
- 分析不同模型/供应商的用量占比
- 重建或回溯本地历史用量统计

## 场景标签

`LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L16: DSH web 插件的用量统计面板：按天 / 按小时的 Token 趋势、GitHub 风格活跃热力图、缓存命中率曲线、按模型与按供应商两种用量拆分（环形占比图 + 明细列表），作为**插件**页中本插件的独立页面，并在左侧栏提供
> L53: **兼容性**：本插件支持 DeepSeek Harness `>= 0.1.7-rc.1`；开发依赖对齐宿主 `0.1.7-rc.2`（CI 的下界任务），另有一条**上界任务**把同一批 `@deepseek-ai/*` 依赖

## 星数曲线

```mermaid
xychart-beta
    title "HaoyueQin/dsh-usage-statistics-panel 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-13", "2027-01-02"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-12-04 28 → 2027-01-02 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0db9a7cf7911` · [字段定义](../../DATASET.md)*

# HaoyueQin/dsh-usage-statistics-panel

⭐ 29 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HaoyueQin/dsh-usage-statistics-panel) · 个人维护 · 中文 README

**DSH web 插件：按天统计 token 用量与缓存命中率的面板**

面向 DeepSeek Harness 的 web 插件，在宿主界面中以独立页面呈现用量统计：52 周活跃热力图、token 趋势堆叠柱状图叠加缓存命中率曲线、按模型与按供应商两种拆分的环形占比图与明细列表。数据采集为观测式，来源为会话事件流、压缩摘要事件与 llm/stream 标题事件，从 provider 上报的用量提取；支持历史回扫、本地持久化到 $DSH_HOME/storages/usage_history.json，数据纯本地无外部依赖。图表均为手绘 SVG，不依赖图表库。要求宿主版本 >= 0.1.7-rc.1，旧宿主需装 0.3.0 及之前版本。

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

- 按天/按小时 token 趋势、GitHub 风格 52 周热力图与缓存命中率曲线
- 按模型与按供应商两种用量拆分（环形占比图 + 可展开明细）
- 观测式采集三处来源并支持历史回扫与统计重建
- 手绘 SVG 图表随 DSH 主题自适应，数据本地持久化

## 适用场景

- 查看 DeepSeek Harness 中各会话的每日 token 消耗趋势
- 分析不同模型与供应商的用量占比
- 监控缓存命中率以了解输入侧缓存使用情况

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: DSH web 插件的用量统计面板：按天 / 按小时的 Token 趋势、GitHub 风格活跃热力图、缓存命中率曲线、按模型与按供应商两种用量拆分（环形占比图 + 明细列表），作为**插件**页中本插件的独立页面，并在左侧栏提供
> L41: - **本地持久化**：数据写入 `$DSH_HOME/storages/usage_history.json`（storage-domain），纯本地、无外部依赖
> L53: **兼容性**：本插件支持 DeepSeek Harness `>= 0.1.7-rc.1`；开发依赖对齐宿主 `0.1.7-rc.2`（CI 的下界任务），另有一条**上界任务**把同一批 `@deepseek-ai/*` 依赖

## 星数曲线

```mermaid
xychart-beta
    title "HaoyueQin/dsh-usage-statistics-panel 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-26"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-27 28 → 2026-12-26 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `38109dd55206` · [字段定义](../../DATASET.md)*

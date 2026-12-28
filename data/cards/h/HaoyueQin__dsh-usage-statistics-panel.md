# HaoyueQin/dsh-usage-statistics-panel

⭐ 29 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HaoyueQin/dsh-usage-statistics-panel) · 个人维护 · 中文 README

**DSH web 插件：按天/小时的 Token 用量统计面板**

面向 DeepSeek Harness（DSH）用户的 web 插件，以观测方式采集会话事件流中的 token 用量（agent loop 调用、会话压缩、AI 生成的标题三处来源），提供按天/小时趋势、52 周活跃热力图、缓存命中率曲线、按模型与按供应商的环形占比拆分。数据写入本地 storage-domain 纯本地持久化，支持历史回扫与全量重建统计。图表为手绘 SVG 不依赖图表库；需宿主 DSH >= 0.1.7-rc.1，旧宿主需安装插件 0.3.0 及之前版本。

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

- 观测式采集三处数据来源并按 (turn, step)/compactionId 去重归因
- 52 周热力图、堆叠柱状趋势图与缓存命中率曲线，全部手绘 SVG
- 按模型/按供应商双维度拆分，支持展开 Other 桶查看明细
- 历史回扫与『重建统计』全量重放会话日志

## 适用场景

- 查看 DSH 会话的每日/每小时 Token 用量趋势
- 分析缓存命中率与各模型/供应商用量占比
- 在会话底部信息栏显示精确缓存命中与流式吞吐速度

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: DSH web 插件的用量统计面板：按天 / 按小时的 Token 趋势、GitHub 风格活跃热力图、缓存命中率曲线、按模型与按供应商两种用量拆分（环形占比图 + 明细列表），作为**插件**页中本插件的独立页面，并在左侧栏提供
> L53: **兼容性**：本插件支持 DeepSeek Harness `>= 0.1.7-rc.1`；开发依赖对齐宿主 `0.1.7-rc.2`（CI 的下界任务），另有一条**上界任务**把同一批 `@deepseek-ai/*` 依赖
> L71: 面板的数据采集是**观测式**的，共三处来源：会话事件流（`session/event`）中的 `assistant/message` 与 `assistant/chunk`（agent loop 的每次调用）、同一事件流中的 `

## 星数曲线

```mermaid
xychart-beta
    title "HaoyueQin/dsh-usage-statistics-panel 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-13", "2026-12-28"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-29 28 → 2026-12-28 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `8fb95451cc3a` · [字段定义](../../DATASET.md)*

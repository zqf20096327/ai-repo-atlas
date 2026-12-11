# thanasud/apec-telemetry

⭐ 5 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/thanasud/apec-telemetry) · 个人维护 · 中文 README

**Antigravity 插件：本地查看当前模型、任务交接与上下文占用**

面向 Google Antigravity 的侧边栏插件，通过官方 plugin API 读取本地数据：显示当前运行的模型与 effort、任务来源（planner/用户/父 agent）、上下文窗口占用网格与 autocompact 预测、配额池进度条、子 agent 状态、会话成本与速度指标、完整交接历史。本地运行，不向对话增加 token，工具对模型隐藏（visibility: app）。需 Antigravity app 及 agy CLI，Node 22+，UI 预构建于 dist/index.html。目前仅在 macOS 与 Windows 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 128 格上下文占用网格，对照 autocompact 真实预算，附预测与 Compact now 按钮
- 5 小时/每周配额池进度条与耗尽时间预测
- 本地读取 transcripts/quota RPC/MCP 定义，零 token 消耗
- 英/泰双语，浅色/深色主题

## 适用场景

- 查看 Antigravity 会话中当前运行的是哪个模型、任务由谁交接
- 监控上下文窗口占用并在接近上限时手动压缩
- 跟踪各模型配额池余量与重置时间
- 查看会话成本、缓存命中与每模型调用统计

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: **APEC Telemetry** is a live Side Panel for Google Antigravity agent sessions. It answers the two questions you have
> L27: |**Metrics & cost**|Session cost, cache hit, speed (tokens/s, time to first token), thinking share, and calls and c

## 星数曲线

```mermaid
xychart-beta
    title "thanasud/apec-telemetry 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-02 3 → 2026-12-11 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `ae0c277c595a` · [字段定义](../../DATASET.md)*

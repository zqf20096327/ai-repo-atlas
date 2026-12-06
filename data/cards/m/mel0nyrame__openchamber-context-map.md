# mel0nyrame/openchamber-context-map

⭐ 3 · TypeScript · MIT · 推送 2026-11-13 · [GitHub](https://github.com/mel0nyrame/openchamber-context-map) · 个人维护 · 中文 README

**OpenChamber 面板：查看上次模型请求的上下文占用分布**

OpenChamber 的 rail 面板扩展，将当前会话最近一次模型请求的上下文拆分为系统提示、工具定义、用户消息、推理、工具调用与工具结果等类别，以 200 格可视化地图与分类明细展示 token 占用及剩余空间。分两部分实现：OpenChamber 扩展（面板+Service）与 OpenCode 进程内插件 Collector，在请求发出前记录组装好的内容；token 由字符数估算并按最近助手消息校准。支持快照持久化恢复、中英文界面。要求 macOS/Linux、OpenChamber 2.7+、OpenCode 2.2.2+，开发需 Bun 1.3+。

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

- 200 格上下文地图按类别着色，含明细下钻与条目预览
- OpenCode 进程内 Collector 在请求发出前捕获组装内容
- 快照摘要持久化，重启后可恢复显示最近上下文
- 支持 Window/Fit 两种缩放口径与基线快照标记

## 适用场景

- 查看一次请求的上下文被系统提示和工具定义占了多少
- 排查上下文窗口剩余空间的实际使用情况
- 在 OpenCode 重启后回看上次请求的上下文构成

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: Context Map is an OpenChamber rail panel that shows where the current session's last model request spent its contex
> L125: - **OpenCode Collector**: an in-process OpenCode plugin that records the assembled system prompt, tools, and messa
> L127: The panel keeps only the last request per session. Snapshots live in memory, and the Collector also persists a sum

## 星数曲线

```mermaid
xychart-beta
    title "mel0nyrame/openchamber-context-map 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ff1280033af8` · [字段定义](../../DATASET.md)*

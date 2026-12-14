# dk-labs-dev/flightpath

⭐ 8 · TypeScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/dk-labs-dev/flightpath) · [官网](https://github.com/dk-labs-dev/flightpath/blob/main/docs/guide.md) · 个人维护

**为 Claude Code 会话做实时记录、可视化与改进建议的工具**

作为 Claude Code 插件运行，将每个会话实时记录为浏览器中可浏览的时间线：逐步展示提示、工具调用与子代理，追踪上下文增长来源，并可在任意步骤查看当时的完整上下文内容（系统提示、工具、CLAUDE.md、skills）。内置 coach 在会话运行中给出具体改进建议并附原因与可复制的修改文本。所有记录仅存本机，不向模型上下文添加内容，命令在本机应答、不消耗 token。要求 Node 24+ 与较新的 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时记录会话步骤：每步的命令、耗时与上下文增量
- 上下文随时间变化视图与 auto-compact 前余量提示
- 任意步骤的完整上下文快照（含各部分大小）
- 运行中的 coaching 建议：deny 规则、未用 skills、过大的启动文件等

## 适用场景

- 排查 Claude Code 会话中上下文膨胀的来源
- 根据建议优化 CLAUDE.md、skills 与 deny 规则配置
- 审查子代理与工具调用的执行轨迹

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: Flightpath runs alongside Claude Code and turns each session into a live, explorable timeline in your browser. Follo
> L17: Flightpath also needs a current Claude Code. Version 1.0 is tested on Claude Code 2.1.318.
> L22: /plugin marketplace add dk-labs-dev/flightpath

## 星数曲线

```mermaid
xychart-beta
    title "dk-labs-dev/flightpath 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-12 8 → 2026-12-14 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `36990eb6a865` · [字段定义](../../DATASET.md)*

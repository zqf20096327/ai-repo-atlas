# Hakubisual/pase-omo

⭐ 39 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Hakubisual/pase-omo) · [官网](https://github.com/code-yeongyu/omo) · 个人维护

**在 Paseo 中原生运行 OmO agent 的插件：DAG 工作流看板与移动端 UI**

为 Paseo 宿主提供的插件，将 OmO 5 作为引擎接入：在 Paseo 模型选择器中注册 OmO 的模型、支持流式输出与 tool calls、task() 子会话显示为 Paseo 会话。每个 workflow 运行以看板形式呈现——按 wave 分列、节点卡片显示状态/耗时/tokens per second，边上有流动动画；OmO 提问经 Paseo 原生问题卡回答，每轮结束生成一张 todo 卡。界面适配手机（横向滚动布局）。要求 Paseo ≥0.8.0 与已安装的 OmO 5（Bun 全局安装或 PATH 中的 omo），通过 paseo plugin add 安装。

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

- OmO 作为 provider 接入 Paseo 模型选择器，支持流式、tool calls 与子会话
- workflow 运行的 DAG 看板：按 wave 分列、节点状态/耗时/吞吐展示
- OmO 提问经 Paseo 原生问题卡回答，每轮一张 todo 卡
- 手机端同一看板，横向滚动与子任务抽屉适配

## 适用场景

- 在 Paseo 中运行 OmO agent 并可视化其工作流执行过程
- 在手机上查看与审批 agent 的进行中任务和提问
- 集中浏览、分组管理 OmO 的会话、运行与任务记录

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: OmO 5 changed how it talks to its hosts, and this plugin now speaks it directly:
> L99: |**OmO provider**|OmO in Paseo's model picker, with streaming, tool calls and child sessions in Paseo's chat|
> L109: - **Paseo 0.8.0 or newer** (declared in `paseo-plugin.json`). The plugin is

## 星数曲线

```mermaid
xychart-beta
    title "Hakubisual/pase-omo 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-15", "2026-12-20"]
    y-axis "stars" 37 --> 40
    line [39, 38, 39, 39]
```

2026-11-21 39 → 2026-12-20 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `efd4ef54a074` · [字段定义](../../DATASET.md)*

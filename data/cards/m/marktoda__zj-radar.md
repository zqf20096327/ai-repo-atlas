# marktoda/zj-radar

⭐ 76 · Rust · MIT · 推送 2026-11-19 · [GitHub](https://github.com/marktoda/zj-radar) · [官网](https://crates.io/crates/zj-radar) · 个人维护

**为 Zellij 用户提供跨标签页的 AI agent 状态侧栏**

一个 Zellij 插件（WASM）加配套 CLI，在已运行的 Zellij 会话内固定一个左侧栏，显示每个标签页中 AI agent（Claude Code、Codex、Opencode、pi、omp）的工作、等待、完成或失败状态，点击行可跳转到对应标签页。Agent 通过 hooks 经 `zellij pipe` 广播版本化 JSON 状态，插件以推送驱动渲染，不做轮询。它不启动、包装或接管 agent，本身仅展示状态并支持桌面通知与跨会话计数。需 Zellij 0.44.3+；无 producer 时只列出标签页、不显示 agent 状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- per-tab/per-pane 的 agent 状态侧栏，四种状态图标与跳转定位
- 通过 `zj-radar setup` 为 5 种 agent 接入状态广播（hooks/bridge 插件）
- 推送驱动，不轮询面板，无逐事件阻塞调用
- Shell 命令（构建、测试、dev server）也显示状态，支持桌面通知

## 适用场景

- 同时开多个标签页跑 Claude Code 时快速找到需要授权的那个
- 在多 agent 长任务运行中监听完成/失败状态并收到桌面通知
- 保持现有 Zellij 工作流，不引入新终端或编排器

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L3: A Zellij sidebar that shows what every AI agent in your
> L37: already run. It does not launch, wrap, or own your agents.
> L88: Agent hooks broadcast a small versioned JSON payload (`zj_radar.status.v1`)

## 星数曲线

```mermaid
xychart-beta
    title "marktoda/zj-radar 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-19", "2026-11-27", "2026-12-02", "2026-12-03"]
    y-axis "stars" 65 --> 77
    line [69, 66, 74, 75, 74, 75, 76, 76]
```

2026-10-31 69 → 2026-12-03 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `cd16d9b5066e` · [字段定义](../../DATASET.md)*

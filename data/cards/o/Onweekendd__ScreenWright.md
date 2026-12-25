# Onweekendd/ScreenWright

⭐ 30 · TypeScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/Onweekendd/ScreenWright) · [官网](https://screenwright.design) · 个人维护 · 中文 README

**用自然语言或 Figma 链接搭数据大屏的 AI 原生 BI 编辑器**

B/S 架构的数据大屏/BI 可视化编辑器：编辑器（Vue 3）与 Agent 服务（Hono + Mastra）为两个独立进程，通过 SSE 流式通信。Agent 根据自然语言或 Figma 链接生成组件、接入数据并配置联动，实时同步到画布，改动前可审批、可回溯；内置 76+ 物料组件，Artifact App 子系统可在沙箱中写 Vue 代码实时预览。后端需 PostgreSQL（pgvector），支持按 ROLE 拆分 api/ai/worker 多进程部署，Docker Compose 提供 7 服务编排。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对话式或 Figma 导入生成大屏，Agent 自动分区、挑组件、生成 Schema 并排版
- 76+ 内置物料组件，可导出脱离编辑器运行的静态包
- Agent 与人工编辑双写路径统一落库，多对话 Tab 用 Promise 队列串行化
- 生图等长任务经 BullMQ 队列由 worker 进程消费

## 适用场景

- 用对话描述需求快速生成 BI 大屏
- 把 Figma 设计稿导入成可编辑的大屏
- 生成的组件覆盖不到时在沙箱里写 Vue 实现自定义效果
- 搭好的大屏存成模板复用

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: AI 原生的数据大屏 / BI 可视化编辑器。跟 Agent 描述需求，或者给一个 Figma 链接，它会直接在画布上创建组件、接上数据、配好联动，产出一个可以继续在编辑器里改的大屏。
> L21: 编辑器（`apps/app`）和 Agent 服务（`servers/server`）是两个独立进程：编辑器管画布渲染和交互，Agent 服务管规划、调用工具、读写大屏数据，两者之间用 SSE 流式通信。
> L70: 按角色填模型配置：`REASONING_MODEL_*`（推理）、`VISION_MODEL_*`（视觉）、`EMBEDDING_MODEL_*`（嵌入），均按 OpenAI 兼容端点处理；也可以全部留空，启动后在「设置」页填。其

## 星数曲线

```mermaid
xychart-beta
    title "Onweekendd/ScreenWright 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-26 30 → 2026-12-25 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cea4fecaa2ef` · [字段定义](../../DATASET.md)*

# yenava/wayfarer-3d

⭐ 3 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/yenava/wayfarer-3d) · [官网](https://yenava.github.io/wayfarer-3d/) · 个人维护 · 中文 README

**让 AI Agent 规划并 3D 预演自由行路线的静态地图应用**

纯前端、零后端的 3D 旅行沙盘：用 MapLibre GL v5 渲染 3D 地形与建筑、Leaflet 渲染 2D 地图，内置六大决策模块（概览/行程/交通/住宿/预算/行前准备）、电影级路线漫游与自然光照模拟。数据 100% 数据驱动，新增路线不需改引擎代码，附带 Node 脚本校验住宿晚数、预算守恒、时间轴冲突等 14 项规则。主要用法是克隆到本地后由 AI Coding Agent 按 AGENTS.md 的话术生成与修改路线数据；无构建、无 npm install，本地起静态服务即可浏览内置的 6 套日本路线样例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MapLibre GL v5 3D 地形/建筑渲染与电影级沿线飞行漫游
- 六大决策模块：概览 KPI、交通接驳、10 类预算账本、行前任务中心
- 100% 数据驱动 + 14 项业务规则自动校验脚本（零依赖 Node 18+）
- 提供 AGENTS.md 与 4 类 Prompt 话术供 AI Agent 生成/微调路线

## 适用场景

- 出发前在 3D 地图上预演整趟自由行的节奏与开销
- 让 AI Agent 依据模板为任意目的地生成新路线
- 多套路线方案横向对比与预算微调
- 浏览器中直接浏览内置的日本旅行样例路线

## 场景标签

 · 领域:旅行/地图可视化

## 证据(README 行号)

> L4: > 零后端、零 API Key、100% 数据驱动与开源免费地理数据栈——让任何 AI Agent 为你规划真实可落地的自由行，并通过 **六大决策模块（旅行概览 / 行程地图 / 交通出行 / 住宿美食 / 旅行预算 / 行前准备
> L66: 本项目最酷的用法，是**把它克隆到本地后，用你喜欢的 AI Coding Agent（如 Antigravity、Claude Code、Cursor、Codex 等）打开这个文件夹**，直接用自然语言对话，让 Agent 为你定
> L127: - **纯原生 ES Modules + HTML5 + CSS3**（无需打包构建、无需 `npm install`）

## 星数曲线

```mermaid
xychart-beta
    title "yenava/wayfarer-3d 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `eff2db8b0c3d` · [字段定义](../../DATASET.md)*

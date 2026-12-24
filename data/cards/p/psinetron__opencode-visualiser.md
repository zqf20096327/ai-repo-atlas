# psinetron/opencode-visualiser

⭐ 202 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/psinetron/opencode-visualiser) · [官网](https://github.com/psinetron/opencode-visualiser/blob/main/README.md) · 个人维护

**把 OpenCode 终端日志可视化为 2D 像素办公室的插件**

一个 OpenCode 插件：读取 agent 的终端活动日志，在浏览器窗口中实时渲染为 2D 像素办公室场景，展示 agent 执行工具、搜索文件、写代码时的角色动画。支持多个 agent（Explore、Scout 等）同处共享办公空间，每个 agent 自动分配像素皮肤并存于 .opencode/viz-skin.json 可手动编辑。无独立依赖，依赖 OpenCode 自带的 Bun 运行时，占用 localhost:5173 端口。分 OpenCode 1.x（1.16+）与 2.x 两种安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时将 OpenCode agent 活动渲染为 2D 像素办公室动画
- 多 agent 同时在同一共享办公空间可视化
- 每个 agent 自动分配像素皮肤，可经 viz-skin.json 自定义
- 零依赖安装，复用 OpenCode 捆绑的 Bun 运行时

## 适用场景

- 监控 OpenCode 多 agent 并行执行任务时的实时状态
- 以游戏化界面直观了解 agent 工具调用与编码过程
- 为不同 agent 配置自定义像素角色皮肤

## 场景标签

 · 领域:开发工具/可视化

## 证据(README 行号)

> L7: **Turning raw OpenCode terminal logs into cozy 2D pixel office chaos.** Watch your agents work, idle, and celebrate 
> L15: - **Real-time Visualization:** Watch your OpenCode agents move around their office as they execute tools, search fi
> L20: - **Zero Friction Launch:** No dependencies to install — runs on the Bun runtime bundled with OpenCode. Launches a 

## 星数曲线

```mermaid
xychart-beta
    title "psinetron/opencode-visualiser 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 192 --> 203
    line [193, 194, 195, 197, 199, 200, 201, 202, 202]
```

2026-11-25 193 → 2026-12-24 202（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b6d697c7fc76` · [字段定义](../../DATASET.md)*

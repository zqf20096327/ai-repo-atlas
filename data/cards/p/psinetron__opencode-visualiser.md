# psinetron/opencode-visualiser

⭐ 202 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/psinetron/opencode-visualiser) · [官网](https://github.com/psinetron/opencode-visualiser/blob/main/README.md) · 个人维护

**把 OpenCode agent 终端日志可视化为 2D 像素办公室的插件**

一个 OpenCode 插件，读取 agent 运行时的终端日志，在浏览器窗口中以 2D 像素办公室场景实时呈现多个 agent 的移动、执行工具、搜索文件、写代码等状态。每个 agent 有独立皮肤（存于 .opencode/viz-skin.json）与待机/行走/工作/反应动画，多个实例共享同一办公室场景。无额外依赖，运行在 OpenCode 自带的 Bun 运行时上，通过原生系统调用启动独立 Chrome 应用窗口。支持 OpenCode 1.x（1.16+）与 2.x，含端口自动发现与实例接管机制。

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

- 实时可视化多个 OpenCode agent 在共享像素办公室中执行工具/搜索/写代码
- 每 agent 独立像素皮肤与 5 套专属动画（idle/walk/work/reaction）
- 零依赖安装，运行于 OpenCode 内置 Bun 运行时，经原生调用启动 Chrome 应用窗口
- 本地端口自动发现（5173-5192）与宿主退出后实例接管

## 适用场景

- 在 OpenCode 中运行多 agent 编排时直观查看各 agent 的实时状态
- 为 AI 编码工作流增加游戏化的监控视图
- 通过编辑 viz-skin.json 自定义各 agent 的外观

## 场景标签

 · 领域:开发工具/agent 可视化

## 证据(README 行号)

> L15: - **Real-time Visualization:** Watch your OpenCode agents move around their office as they execute tools, search fi
> L20: - **Zero Friction Launch:** No dependencies to install — runs on the Bun runtime bundled with OpenCode. Launches a 
> L29: opencode plugin add psinetron-opencode-visualizer

## 星数曲线

```mermaid
xychart-beta
    title "psinetron/opencode-visualiser 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 193 --> 203
    line [194, 195, 197, 199, 200, 201, 202, 202]
```

2026-11-26 194 → 2026-12-25 202（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0f9ed90e234a` · [字段定义](../../DATASET.md)*

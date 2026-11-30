# edgehero/pi-dispatch

⭐ 201 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**自托管编排多个 AI 编码代理后台运行并管控花费的工具**

pi-dispatch 在用户自己的电脑或服务器上后台运行 pi 编码代理，把代理从旁操作扩展为成群运行。每个任务在一次性密封容器中执行，花费达到用户设定上限即停止；GitHub/GitLab 项目默认在拟议变更处停下，由人决定是否合并。工作模式分三档：伴随监督、需要时询问、完全后台（第二代理复核）。本地网页控制台实时汇总所有任务状态。安装需 Docker 与 Node.js 22.19+，经 npm 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个任务在密封的一次性容器中运行，结束后销毁
- 任务启动前检查花费上限，超限即拒绝
- in loop / near loop / out of loop 三档参与模式逐类工作选择
- 本地控制台页面实时展示全部任务与零人工率统计

## 适用场景

- 给 issue 打标签后自动触发修复任务
- 夜间定时跑整理类代码任务
- 多项目让代理群后台处理，人只审核最终变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L19: a sealed box that is thrown away afterwards, stops at the spending limit you set, and shows up live on one web page
> L24: It is free and open source. You pay your AI provider for what the agent uses, or use a subscription you already hav

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 12 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 186 --> 202
    line [188, 189, 187, 195, 196, 197, 196, 197, 198, 199, 200, 201]
```

2026-10-28 188 → 2026-11-30 201（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c4034c54cc03` · [字段定义](../../DATASET.md)*

# josephgoksu/TaskWing

⭐ 90 · Go · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/josephgoksu/TaskWing) · [官网](https://taskwing.app) · 个人维护

**为开发者编排编码 agent 的任务执行工具**

Go 编写的 CLI 编排工具：将一个开发任务拆为互不重叠的文件路径，在隔离沙箱（boat 云端或本地 Docker）中由多个编码 agent 并行构建；独立会话先编写用户批准的隐藏验收测试，合并后在干净沙箱中运行测试，失败结果反馈给对应 agent 重试，网页变更时截图供独立会话审查，最终产出单个 draft PR。API key 经本机代理隔离，沙箱内不接触密钥。需要 bash、git、claude CLI 与 gh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 隐藏验收测试先于构建编写，构建 agent 不可见
- 多 agent 并行：每片段一个沙箱与一个 agent，支持 --route 混合模型
- 合并后干净沙箱运行测试，失败反馈给对应 agent 重试一轮
- 网页变更自动生成手机/桌面双宽度截图供审查

## 适用场景

- 跨多个文件或包的开发任务自动拆分并行构建
- 用作者未见过的隐藏测试验证 bug 修复（taskwing hunt）
- 让编码 agent 产出经测试的单一 draft PR 供人工审查

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Agents build your task in sandboxes, a hidden exam tests it, a fresh reviewer finds what is wrong, and the agents f
> L37: 1. **Plan and hidden exam:** your own Claude (or any agent) splits the task into separate paths. A fresh session wr
> L38: 2. **Parallel build:** one sandbox (`boat` or `docker`) and one agent per piece, all the same or mixed (`--route`).

## 星数曲线

```mermaid
xychart-beta
    title "josephgoksu/TaskWing 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-27"]
    y-axis "stars" 88 --> 91
    line [89, 90, 90]
```

2026-11-28 89 → 2026-12-27 90（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7fc4250fb467` · [字段定义](../../DATASET.md)*

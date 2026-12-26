# edgehero/pi-dispatch

⭐ 206 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**自托管控制面：在自有基础设施上批量运行编码代理**

pi-dispatch 是一个在用户自己的电脑或服务器上后台运行 pi 编码代理的控制面。任务以一次性密封容器执行，可设置消费上限，状态在一个本地 Web 控制台（localhost:4790）实时展示；在 GitHub/GitLab 项目上默认止步于提议变更，由人决定是否合并。使用方式分 in/near/out of the loop 三档：手动跟随、停下提问、定时或事件触发并由第二个代理做 AI 审查。需要常开机器、Docker 与 Node.js 22.19+，自带浏览器控制台、doctor 检查与服务管理命令。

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

- 每个任务在一次性密封容器中运行并有消费上限
- in/near/out of the loop 三档参与度控制，逐任务类别设置
- 触发器支持定时、issue 标签与评论，第二代理可审查变更
- Zero touch 指标统计近 7/30/90 天需人工介入比例

## 适用场景

- 给仓库 issue 打标签自动触发修复任务
- 夜间定时批量整理代码（如补类型标注）
- 服务器上无人值守运行代理群并按预算控制开销

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L20: on GitHub or GitLab, the work stops by default at a proposed change, so what ships stays a person's decision.
> L35: Docker and Node.js 22.19 or newer, and a key from an AI

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-26"]
    y-axis "stars" 197 --> 207
    line [198, 199, 200, 201, 202, 203, 202, 203, 204, 205, 206, 206]
```

2026-11-27 198 → 2026-12-26 206（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ed07f05c0e10` · [字段定义](../../DATASET.md)*

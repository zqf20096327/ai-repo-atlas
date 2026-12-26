# KelaoHu/dsh-lowtide

⭐ 175 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/KelaoHu/dsh-lowtide) · 个人维护 · 中文 README

**给 dsh 用户做离峰定时批量执行任务并生成报告的插件**

DeepSeek Harness (dsh) 的插件：用户随时把任务放入队列，经人工放行后在设定的低价时段自动执行，次日查看报告。提供 single/iterative/sampling/review 四种执行策略、三级自治等级（逐任务/批量/全自动）、workspace 沙箱与文件锁、每日预算、价格账本；宿主端为 Node.js，界面端为 React，一次构建同时服务桌面与 Web。运行前提为 Node 22/24 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种执行策略（单次/迭代/采样/评审）与三级自治等级
- 人工放行机制：任务须由用户确认才能进入运行队列
- 五道 preflight 门（workspace 存在、git HEAD、文件锁 sha256、时间窗、预算）
- 168 个单元测试与 10 个端到端测试，CI 覆盖 ubuntu/windows × node 22/24

## 适用场景

- 下班前把待办任务排队，离峰时段自动运行，早上看报告
- 写作用采样策略一次产出多个候选自行挑选
- 常驻服务器上通过 API 远程提交任务并全自动执行

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: lowtide is a plugin for DeepSeek Harness (dsh). The problem it solves is plain and perfectly natural:
> L118: **The Cordis microkernel.** dsh runs on the Cordis microkernel plugin ecosystem: every capability is a plugin, and

## 星数曲线

```mermaid
xychart-beta
    title "KelaoHu/dsh-lowtide 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 173 --> 184
    line [182, 183, 182, 181, 178, 176, 175, 174, 175]
```

2026-11-27 182 → 2026-12-26 175（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c2eef9a35b03` · [字段定义](../../DATASET.md)*

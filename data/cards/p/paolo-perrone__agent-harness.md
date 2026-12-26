# paolo-perrone/agent-harness

⭐ 21 · Python · MIT · 推送 2026-11-20 · [GitHub](https://github.com/paolo-perrone/agent-harness) · 个人维护

**用五层可运行示例讲解 agent harness 护栏的教程仓库**

配套《The Complete Guide to Agent Harnesses》的代码教程：按执行边界、沙箱、记忆持久化、验证循环、上下文管道五层组织，每层提供护栏开启与关闭两种可运行脚本，模型由脚本化替身（约 40 行的 fake_agent）替代，全部示例无需 API key 且差异可复现。附带 run_all.py 与 test_harness.py 断言每个差异，harness.py 单文件可复制到自己项目中包装 execute；另有 n8n 中用 gpt-4.1 重跑失败 1 的 60 次运行记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五层护栏各有开启/关闭对照脚本，差异可由 test_harness.py 断言
- 脚本化模型替身使全部示例在无 API key 下可复现
- harness.py 单文件、零依赖，可复制到自有 agent 项目
- n8n + gpt-4.1 上 60 次真实模型运行的失败 1 复现数据

## 适用场景

- 学习 agent harness 各层护栏及其防止的失败模式
- 把 harness.py 复制进自己的 agent 循环加执行边界
- 在不花 provider 费用的情况下做确定性 harness 测试

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L6: Companion to The Complete Guide to Agent Harnesses (With Code).
> L8: > Every demo here runs on stock Python with nothing installed. The model is a scripted
> L14: This repo ships five layers. For each one you can run the layer with its guard on,

## 星数曲线

```mermaid
xychart-beta
    title "paolo-perrone/agent-harness 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-14", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [20, 19, 20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `276d7d3acfe3` · [字段定义](../../DATASET.md)*

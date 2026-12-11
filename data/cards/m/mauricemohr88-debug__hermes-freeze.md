# mauricemohr88-debug/hermes-freeze

⭐ 3 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/mauricemohr88-debug/hermes-freeze) · 个人维护

**Hermes Agent 插件：任务执行一次后冻结，重放零模型调用**

Hermes Agent 的插件：让 agent 完成一次任务时通过 hooks 记录每轮工具调用，/freeze 将参数分类为常量、绑定、模板与循环并编译为受限 Python 函数，之后 hermes freeze run 重放工作流且不做模型调用。重放在漂移（工具错误、退出码变化、字段缺失等）时停止，不覆盖用户改过的文件；编译代码运行在隔离的 python -I 进程中，支持 cron 定时与 --fallback agent。需 Hermes Agent 0.23.0 或更高版本。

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

- 录制→分析→编译→重放四步流程，重放 0 模型调用
- 工具参数分类为常量/绑定/模板/循环，列表遍历编译为 foreach 以处理新数据
- 漂移检测：工具错误、退出码变化、字段缺失或类型变化等即停止
- 编译代码运行于隔离 python -I 进程，静态检查拒绝危险导入与访问

## 适用场景

- 让 agent 处理每日新到的 CSV 数据而无需每次调用模型
- 把重复性 agent 任务设为 cron 定时无 agent 作业
- 在数据结构变化时自动停止重放以避免错误结果

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9:  Let Hermes do a task once, then replay it without the model.
> L60: 4. **Replay.** `hermes freeze run <name>` calls Hermes' own tools through `ctx.dispatch_tool`,
> L163: - Needs Hermes 0.23.0 or later.

## 星数曲线

```mermaid
xychart-beta
    title "mauricemohr88-debug/hermes-freeze 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `45bbbb2c14eb` · [字段定义](../../DATASET.md)*

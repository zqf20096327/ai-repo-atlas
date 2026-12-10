# Fallsnacode13/cursor-composer-loop-breaker

⭐ 10 · 推送 2026-12-09 · [GitHub](https://github.com/Fallsnacode13/cursor-composer-loop-breaker) · 个人维护

**为 Cursor Agent Mode 防无限循环与省 token 的后台监控工具**

一个挂接本地 Cursor IDE 工作流的后台执行监控守护进程：拦截重复的文件变更模式（同一代码块被反复修改超过阈值即中止执行管线），在长推理循环耗尽配额前强制逻辑检查点，并在多文件自主重构前创建可一键回滚的临时快照，拦截规则可通过项目 JSON 配置自定义。面向使用 Cursor Composer/Agent Mode 的开发者，README 称可减少高级模型订阅额度的消耗。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拦截重复文件变更模式并中止执行管线（阈值可配置）
- 长推理循环前强制逻辑检查点以减少 token 消耗
- 多文件重构前自动创建快照，支持一键回滚
- 通过项目 JSON 配置定义自定义拦截/校验规则

## 适用场景

- Cursor Agent Mode 多文件重构陷入反复改写时自动中断
- 控制高级模型订阅额度在长推理循环上的消耗
- 大范围重构前保存快照以便一键回滚

## 场景标签

 · 领域:开发者工具/IDE 辅助

## 证据(README 行号)

> L9: With the recent integration of heavyweight reasoning models like **Claude Opus 4.8** and **Fable 5**, Cursor’s multi
> L11: This background execution monitor hooks directly into your local IDE workflow, acting as an active guardrail that i

## 星数曲线

```mermaid
xychart-beta
    title "Fallsnacode13/cursor-composer-loop-breaker 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `0b9bbe54ba3e` · [字段定义](../../DATASET.md)*

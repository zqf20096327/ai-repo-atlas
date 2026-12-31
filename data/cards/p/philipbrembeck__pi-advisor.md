# philipbrembeck/pi-advisor

⭐ 86 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/philipbrembeck/pi-advisor) · [官网](https://www.npmjs.com/package/pi-advisor-flow) · 个人维护

**Pi 编码代理的双模型顾问/执行者工作流插件**

为 Pi 编码代理及其衍生运行时提供的插件：保持快速 Executor 模型执行实现工作，仅在重大决策、停滞状态和最终审查时调用独立 Advisor 模型给出第二意见。Advisor 只标记风险、质疑假设、建议检查项，不接管会话也不运行工具。提供按需与门控审查、工具调用循环检测、双模型与白名单配置、图像审查、上下文与隐私控制及成本跟踪。通过各 harness 原生机制安装单个 npm 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Executor/Advisor 双模型分离，同模型配置默认跳过
- 重复工具调用自动循环检测（proceed/revise/blocked）
- 门控审查：pre-plan、反复失败、完成时触发
- 隐私控制：秘密脱敏、上下文预算、图像数量与体积上限

## 适用场景

- 让强模型只在关键节点审查，控制编码代理成本
- 代理反复失败或卡住时自动请求第二意见
- 提交前由 Advisor 做最终风险审查
- 跨多个 Pi 系运行时统一使用同一插件

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A second-opinion workflow for Pi coding agents, inspired by "Steering Black-Box LLMs with Advisor Models" and Claude
> L9: Keep implementation on a fast **Executor** model and borrow a smarter **Advisor** model only for big decisions, stal
> L36: One npm package, installed through each harness's native mechanism. Verified by the integration smoke suite (docs):

## 星数曲线

```mermaid
xychart-beta
    title "philipbrembeck/pi-advisor 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 72 --> 87
    line [73, 74, 75, 77, 78, 79, 78, 79, 80, 81, 82, 83, 84, 85, 86]
```

2026-12-02 73 → 2026-12-31 86（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `763b1371ca4f` · [字段定义](../../DATASET.md)*

# z11y11w/dsh-subagent-tool-guard

⭐ 3 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/z11y11w/dsh-subagent-tool-guard) · 个人维护 · 中文 README

**DSH 子代理工具白名单插件：只保留其 preset 声明的工具**

面向 DSH（DeepSeek Harness）的插件，解决子代理继承全局层全部工具的问题：对每个子代理计算「preset 视角可见工具 − 全局层工具」差集作为白名单，主代理不受影响。提供 subagent_tool_report 只读自检工具、extraAllow/teamAllow 补回通道、skipPresets 配置与急救环境变量。Host-only bundle，无构建步骤、无运行时依赖、不联网；兼容 DSH 0.2.x 与 0.3.x，MIT 许可。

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

- 显式差集计算白名单，免疫全局层后续新增工具
- subagent_tool_report 只读工具展示各子代理实际保留的工具数
- extraAllow/teamAllow 两条显式放行通道，Team 默认保底 team_task_*
- 兼容 DSH 0.2.x 与 0.3.x 的工具 API 自动检测

## 适用场景

- 限制后台派发的子代理只能用其 preset 声明的工具
- Team 多代理场景下保留 team_task_* 工具同时收紧其他权限
- 派活前用自检报告确认某个 preset 的子代理可用工具数

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: DSH 里，一个 agent 能看到的工具 = **全局层 + 祖先层 + 自己这层**。而 agent preset 里的插件行是挂在一个独立的 standing scope 上的，对 agent 而言属于「继承来的」。结果是：
> L15: 本插件只对**子代理**动手：把继承来的工具全部移除，只保留该子代理自己 preset 声明的那几个。
> L48: 装好之后，子代理只能用它自己 preset 里声明的工具；主代理完全不受影响。Host-only bundle，没有构建步骤、没有运行时依赖、不联网。

## 星数曲线

```mermaid
xychart-beta
    title "z11y11w/dsh-subagent-tool-guard 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `630f6f40a444` · [字段定义](../../DATASET.md)*

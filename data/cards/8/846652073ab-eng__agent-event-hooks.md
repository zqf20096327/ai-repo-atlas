# 846652073ab-eng/agent-event-hooks

⭐ 83 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/846652073ab-eng/agent-event-hooks) · [官网](https://846652073ab-eng.github.io/agent-event-hooks/) · 组织维护 · 中文 README

**给 AI agent 运行时挂的事件钩子中间件层**

Node.js 编写的 agent 运行时事件中间件：提供七个生命周期事件、洋葱式 handler 链与 YAML 配置驱动规则，可在不改宿主源码的情况下注入 system prompt、拦截工具调用、按轮次/时间延迟触发。附带的 fold.js 流过滤器检测模型拒答并折叠重取（自报 F1 0.933）。guard 动作在工具派发前按路径/网络/次数契约直接 deny。要求 Node >= 20，无第三方依赖，通过插件节点挂载，宿主事件需写映射表适配。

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

- 七个生命周期事件 + 洋葱中间件 + YAML 规则链
- tools/pre-execute 上的 guard 硬闸：派发前按路径/网络/操作次数 deny
- fold.js 拒答折叠流过滤器，可脱离引擎单独 import
- at 原语支持按轮次或时间点延迟注入

## 适用场景

- 拦截 agent 的越界命令与公网出口请求
- 按轮次向模型注入上下文而不改宿主源码
- 折叠历史中的拒答轮避免后续输出被牵着走
- 为自研 agent 宿主接入统一的事件钩子规范

## 场景标签

`网络安全` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L42: 给 AI agent 运行时用的通用钩子层：**七个生命周期事件 + 洋葱中间件 + 配置驱动规则**，另带一个可选的拒答折叠流过滤器。
> L245: 事件名是本库的**规范名**，不是任何一家宿主的内置名字。接一个新宿主只要写一张映射表，规则链、fold、deferred 三块都是纯函数，不用改。
> L146: - 宿主侧接口只有两处：`ctx.on(event, handler)` 与 `ctx.provide/tools.register`。换宿主时改这两处即可，规则链与 fold 都是纯函数。

## 星数曲线

```mermaid
xychart-beta
    title "846652073ab-eng/agent-event-hooks 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 90
    line [6, 66, 83]
```

2026-12-04 6 → 2026-12-06 83（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1b8dc56e5038` · [字段定义](../../DATASET.md)*

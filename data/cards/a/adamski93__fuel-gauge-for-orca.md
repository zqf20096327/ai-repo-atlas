# adamski93/fuel-gauge-for-orca

⭐ 8 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/adamski93/fuel-gauge-for-orca) · 个人维护

**Orca 用户的跨 45 个 agent 提供商用量监控与同层路由插件**

由 Orca 插件加一个配套 agent skill 组成的工具：插件读取各提供商的配额窗口与重置时间，在状态栏和侧面板展示用量；skill 帮助编排 agent 在同层级的模型中找到仍有余量的提供商，订阅配额优先于计量 API。覆盖 Orca 可启动的 45 个 agent，检测已安装项并读取各提供商暴露的用量数据；无法承载时先向用户呈现选项再降级或付费。安装需 Orca 1.4.248+，经指纹审批机制授予 trusted-worker 权限运行。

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

- 读取 45 个 Orca agent 提供商的用量窗口与重置时间
- 状态栏用量面板：按 5 小时/周/模型池等窗口展示百分比与余额
- 自适应路由：比较用量、消耗速率与重置时间，优先用订阅配额
- 指纹审批机制：安装前展示权限与指纹，需 --approve 确认

## 适用场景

- 同时订阅多个编码 agent 提供商，想把任务路由到仍有配额的一方
- Orca 内统一查看各提供商用量而非逐个登录查询
- 在订阅配额耗尽前优先使用，把计量 API 留作最后手段

## 场景标签

`LLM 可观测性` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Fuel Gauge pairs an Orca plugin with an agent skill. The plugin reads provider allowances and reset times, and shows
> L25: The matrix shows four providers as an example. Fuel Gauge knows all **45 agents Orca can launch**: it detects which
> L157: The plugin works without this. The skill helps your AI agent choose a provider that still has room for the next jo

## 星数曲线

```mermaid
xychart-beta
    title "adamski93/fuel-gauge-for-orca 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-02 8 → 2026-12-11 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `7a4d617c7605` · [字段定义](../../DATASET.md)*

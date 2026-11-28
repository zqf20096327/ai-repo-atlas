# iazaran/trace-replay

⭐ 105 · PHP · MIT · 推送 2026-11-25 · [GitHub](https://github.com/iazaran/trace-replay) · [官网](https://iazaran.github.io/trace-replay/) · 个人维护

**Laravel 应用的步骤级追踪、HTTP 回放与 AI 调试提示生成包**

面向 Laravel 应用的执行追踪包：通过 TraceReplay::step() 等 API 手动插桩，或经中间件自动追踪 HTTP 请求、队列任务与 Artisan 命令，记录每步耗时、内存、DB 查询与错误，并以瀑布时间线仪表盘展示。支持确定性 HTTP 回放（默认阻止变更类方法、剥离敏感头、JSON diff）与敏感字段掩码。对失败 trace 生成结构化 AI 修复提示，无需 API key 即可复制使用；配置驱动后可在仪表盘内直接调用。另提供面向 AI agent 的 JSON-RPC API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 步骤级追踪与瀑布时间线仪表盘，含失败通知与概率采样
- 确定性 HTTP 回放：默认阻止非 GET、剥离敏感头、输出 JSON diff
- AI Fix Prompt 无需 API key，可复制到任意 AI 助手使用
- 面向 AI agent 的 JSON-RPC 2.0 端点（list_traces/generate_fix_prompt 等 4 个方法）

## 适用场景

- 排查 Laravel 复杂业务流程中哪一步出错、耗时多少
- 在生产低干扰下以采样方式追踪请求并脱敏存储
- 将失败 trace 的执行上下文交给 AI 助手生成修复建议
- 测试中用 fake() 与断言验证插桩是否生效

## 场景标签

 · 领域:开发工具/调试与追踪

## 证据(README 行号)

> L12: TraceReplay is not a standard error logger. It is a full-fledged **execution tracer** that captures every step of y
> L271: ## 🤖 AI Debugging
> L282: The AI prompt feature works **without any API key**. Copy the generated prompt and paste it into ChatGPT, Claude, 

## 星数曲线

```mermaid
xychart-beta
    title "iazaran/trace-replay 星数(近 5 点)"
    x-axis ["2026-10-26", "2026-10-30", "2026-11-06", "2026-11-25", "2026-11-28"]
    y-axis "stars" 103 --> 106
    line [104, 105, 104, 105, 105]
```

2026-10-26 104 → 2026-11-28 105（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `1f3b689fabfd` · [字段定义](../../DATASET.md)*

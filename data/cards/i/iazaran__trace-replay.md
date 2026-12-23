# iazaran/trace-replay

⭐ 105 · PHP · MIT · 推送 2026-12-22 · [GitHub](https://github.com/iazaran/trace-replay) · [官网](https://iazaran.github.io/trace-replay/) · 个人维护

**为 Laravel 提供步骤级追踪、HTTP 确定性重放与 AI 调试提示**

面向 Laravel 应用的执行追踪包：通过 TraceReplay::step() 手动插桩或中间件自动追踪 HTTP 请求、队列任务与 Artisan 命令，记录每步耗时、内存、DB 查询与状态快照，在自带仪表盘中以瀑布时间线展示，并可安全重放已捕获的 HTTP 请求（默认阻断变更类方法、剥离敏感头）。失败追踪可一键生成结构化 AI 修复提示，无需 API key 即可复制到外部助手；配置驱动后也可直接在仪表盘内获取模型回答，并对外暴露 MCP JSON-RPC 端点供 AI agent 调用。安装走 Composer，数据保留支持定时清理。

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

- 步骤级追踪：手动插桩 API 与队列/Artisan 自动追踪，瀑布时间线 UI
- 确定性 HTTP 重放：默认阻断非 GET 方法、限制目标主机、剥离敏感头
- AI Fix Prompt 生成无需 API key；可选 OpenAI/Anthropic/Ollama 驱动直连
- PII/敏感字段脱敏、概率采样、多租户作用域、W3C Traceparent 支持

## 适用场景

- 排查 Laravel 生产环境复杂业务流程的失败与慢请求
- 重放线上捕获的 HTTP 请求并对比响应 JSON 差异
- 将失败追踪上下文交给 ChatGPT/Claude 生成修复建议
- 通过 MCP 端点让自主 AI agent 查询追踪与触发重放

## 场景标签

 · 领域:开发工具/Web 开发调试

## 证据(README 行号)

> L12: TraceReplay is not a standard error logger. It is a full-fledged **execution tracer** that captures every step of y
> L271: ## 🤖 AI Debugging
> L282: The AI prompt feature works **without any API key**. Copy the generated prompt and paste it into ChatGPT, Claude, 

## 星数曲线

```mermaid
xychart-beta
    title "iazaran/trace-replay 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 103 --> 106
    line [104, 105, 105]
```

2026-11-24 104 → 2026-12-23 105（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `95381bd2930c` · [字段定义](../../DATASET.md)*

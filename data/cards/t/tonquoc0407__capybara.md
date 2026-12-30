# tonquoc0407/capybara

⭐ 12 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/tonquoc0407/capybara) · [官网](https://getcapybara.tonquoc1412.workers.dev/) · 个人维护

**AI agent 的终端 trace 调试器：记录并检视失败、工具调用与成本**

本地运行的 CLI/TUI 工具，将 agent 运行 trace 存入 SQLite，可通过 OTLP、HTTP JSON 事件、Python/Node SDK、Claude Code 会话文件或 JSONL 导入采集；在 TUI 或只读本地 Web 视图中检视失败步骤、工具调用与成本，支持运行对比、回归 fixture 导出、CI 门禁（findings --fail-on）。内置 19 类 findings 检查（16 类确定性被动、3 类需自建端点的 judge），可选 hub 提供项目 token 与共享 Web 工作区。Go 编写，单文件无 CGo 与运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种采集途径：OTLP、HTTP JSON 事件、SDK、Claude Code 会话监听、文件导入
- TUI 提供成本瀑布图、上下文视图、资源监控与 pytest 用例导出
- 19 类 findings 检查，可转 CI 非零退出做回归门禁
- 读取 gen_ai.*、OpenInference、OpenLLMetry、Vercel AI SDK 遥测属性

## 适用场景

- 排查 agent 运行中工具调用失败后的异常回答
- 在 CI 中用 golden fixture 门禁 agent 回归
- 按成本瀑布图定位消耗 token 的回合
- 回放本地 Claude Code 会话日志做失败检视

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  A terminal trace debugger for AI agents.
> L17: Capybara runs locally and stores traces in SQLite. Capture them with OTLP, HTTP JSON events, an SDK, a Claude Code 

## 星数曲线

```mermaid
xychart-beta
    title "tonquoc0407/capybara 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-01 12 → 2026-12-30 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `620d2728b45b` · [字段定义](../../DATASET.md)*

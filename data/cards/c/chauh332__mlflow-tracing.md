# chauh332/mlflow-tracing

⭐ 436 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/chauh332/mlflow-tracing) · [官网](https://chauh332.github.io/mlflow-tracing/) · 个人维护

**Windows 用户的 MLflow Tracing 参考页：记录与调试 LLM/Agent 运行**

面向 Windows 10/11 用户的 MLflow Tracing 参考页面，以问答形式呈现一位文档自动化公司的 ML 平台工程师使用追踪库调试检索 Agent 与聊天管道的日常工作：通过 trace viewer 按时长或错误状态过滤运行、查看 span 树定位失败的文档查找或工具调用、用 @mlflow.trace 装饰器自动生成 span 嵌套、用 mlflow.update_current_trace 打标签、用 mlflow.search_traces 导出 DataFrame 做复盘。附 PowerShell 设置按钮与在线参考页链接，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- span 树展示每次文档查找或工具调用的输入与输出，定位根因
- @mlflow.trace 装饰器对函数与 LLM 客户端自动生成 span 嵌套
- mlflow.search_traces 将匹配运行导入 DataFrame 做事后分析
- 提供 PowerShell 设置按钮与在线参考页

## 适用场景

- 排查检索 Agent 中数据依赖性的失败案例
- 按运行时长或错误状态过滤夜间流量
- 把 run ID 贴到工单中让同事复现问题

## 场景标签

`LLM 可观测性` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L5:  Mlflow Tracing - LLM observability, agent debugging, span inspection, run traces
> L19: An ML platform engineer at a small document automation shop, on Windows, who has used Mlflow Tracing for about a ye

## 星数曲线

```mermaid
xychart-beta
    title "chauh332/mlflow-tracing 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 475
    line [38, 185, 261, 371, 436, 436]
```

2026-12-24 38 → 2026-12-29 436（+398）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9df9bc6ed4a4` · [字段定义](../../DATASET.md)*

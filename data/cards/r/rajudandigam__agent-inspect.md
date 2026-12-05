# rajudandigam/agent-inspect

⭐ 214 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 组织维护

**TypeScript AI agent 运行的本地证据调试与轨迹测试工具包**

面向 TypeScript agent 开发者的本地优先调试与 CI 工具：将 agent 运行记录为本地 JSONL，转化为可读执行树、确定性轨迹检查和可离线验证的 Evidence v2 证据包。核心三环节——view/report/explain 调试执行路径、check 在 CI 中对工具调用顺序与完成性断言、verify-safe/bundle 生成脱敏可校验的离线证据。默认仅捕获元数据，写入时脱敏，无需账号、collector 或默认上传。提供 CLI 与 18 个包的包族，含 LangChain/LangGraph、AI SDK、OpenAI Agents JS 适配与 Vitest/Jest 报告器。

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

- 运行记录保存为本地 JSONL，生成可读执行树与首个因果失败定位
- 确定性轨迹检查：同一 trace 与规则产生同一结果，可在 CI 中以退出码判失败
- verify-safe/bundle 生成脱敏、可离线校验文件哈希的 Evidence v2 证据包
- 提供 LangChain/LangGraph、AI SDK、OpenAI Agents JS 官方适配及 MCP 可选服务

## 适用场景

- 调试本地 TypeScript agent 运行，查看嵌套步骤、工具与 LLM 调用
- 在 CI 中拦截调用了错误工具或错误顺序的 agent 轨迹
- 为 PR、事故或支持交接附带脱敏且可哈希校验的离线证据

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10:  AgentInspect turns TypeScript agent runs into readable execution trees,
> L57: Checks are deterministic and provider-free: the same trace and rules produce the same result. Start with a preset, 
> L107: |LangChain / LangGraph|`agent-inspect` + `@agent-inspect/langchain`|LangGraph guide|

## 星数曲线

```mermaid
xychart-beta
    title "rajudandigam/agent-inspect 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-22", "2026-12-02", "2026-12-05"]
    y-axis "stars" 162 --> 218
    line [168, 166, 211, 212, 213, 214, 214]
```

2026-11-02 168 → 2026-12-05 214（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6f772065b7ff` · [字段定义](../../DATASET.md)*

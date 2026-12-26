# rajudandigam/agent-inspect

⭐ 227 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 个人维护

**TypeScript AI agent 的本地轨迹调试与 CI 检查工具**

面向 TypeScript agent 开发者的本地调试工具：将 agent 运行记录为本地 JSONL 轨迹，生成可读的执行树（含工具调用、LLM 调用、模型与 token 元数据、时长与首个因果失败），并以确定性、不依赖模型提供方的规则在 CI 中校验轨迹（如必需工具与调用顺序），还能生成去重脱敏、带文件哈希的 Evidence v2 离线证据包供 PR/事件评审。默认仅元数据采集，无需账号或上传；框架接入依赖可选适配包；脱敏与 verify-safe 声明为尽力而为而非合规认证。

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

- 本地 JSONL 轨迹生成可读执行树与首个因果失败定位
- 确定性轨迹检查在 CI 中拦截错误工具路径（退出码 0/1）
- Evidence v2 离线证据包：脱敏、清单哈希离线校验
- 18 包家族覆盖 LangChain/AI SDK/OpenAI Agents 适配与 Vitest/Jest 报告器

## 适用场景

- 在 CI 中断言 agent 必须调用 retrieve_policy 且顺序正确
- 本地排查 agent 多步运行中首次失败的因果链路
- 为 PR 或事件评审附上脱敏且可哈希校验的运行证据
- 对 demo-good/demo-regression 做回归轨迹检查

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10:  AgentInspect turns TypeScript agent runs into readable execution trees,
> L54: ### Prevent — fail CI on the wrong trajectory
> L130: AgentInspect owns the laptop-to-PR evidence loop. It complements hosted observability, production trace retention,

## 星数曲线

```mermaid
xychart-beta
    title "rajudandigam/agent-inspect 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 212 --> 228
    line [213, 214, 215, 221, 222, 223, 225, 226, 227, 227]
```

2026-11-27 213 → 2026-12-26 227（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `13c8169ed029` · [字段定义](../../DATASET.md)*

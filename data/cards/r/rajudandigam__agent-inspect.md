# rajudandigam/agent-inspect

⭐ 227 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rajudandigam/agent-inspect) · [官网](https://agentinspect.vercel.app) · 个人维护

**TypeScript AI agent 的本地证据调试与轨迹测试工具**

AgentInspect 将 TypeScript agent 运行记录保存为本地 JSONL，生成可读执行树、确定性轨迹检查与可离线核验的 Evidence v2 证据包。工作流分三步：Debug 查看嵌套步骤、工具调用、LLM 元数据与首个因果失败；Prevent 在 CI 中按 preset 规则对错误轨迹退出非零；Share 生成脱敏、带哈希清单的离线产物。默认仅记录元数据，原始提示/输出需显式开启；无需账号、采集器或默认上传。要求 Node.js ≥20，MIT 许可，发布基线 6.31.52，为 18 个包的固定发布组。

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

- 本地 JSONL 轨迹，一条 trace 支撑调试、CI 阻断与离线分享
- 确定性、无 provider 依赖的轨迹检查，同一 trace 与规则产生同一结果
- 官方适配器覆盖 LangChain/LangGraph、AI SDK、OpenAI Agents JS
- 默认元数据捕获与写入时脱敏，bundle verify 可离线核验文件哈希

## 适用场景

- 在 CI 中拦截工具调用顺序错误的 agent 回归
- 离线查看某次 agent 运行的嵌套执行路径与首个失败点
- 为 PR 或事故复盘附加脱敏且可哈希验证的证据包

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
    x-axis ["2026-11-25", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 212 --> 228
    line [213, 214, 215, 221, 222, 223, 225, 226, 227, 227]
```

2026-11-25 213 → 2026-12-24 227（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `60f6f47a7a6c` · [字段定义](../../DATASET.md)*

# AMD-AGI/GEAK

⭐ 242 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/AMD-AGI/GEAK) · 组织维护

**AMD GPU 上 LLM 服务的 kernel 与调度优化 agent 工具**

GEAK V5 面向 AMD Instinct GPU 上的 LLM 推理服务优化，覆盖请求调度到关键路径 kernel。工作方式是把基准测试或 CI 任务交给编码 agent：复现基线、剖析服务、同时调整服务策略与 kernel 代码，并在原工作负载上测量吞吐、交互性与模型质量。核心机制是持久化规划器 Brain 驱动的动态循环（Plan→Module→Report），各模块（Setup/Baseline/Profile/Optimize 等）以带验收标准的契约形式运行，kernel 搜索默认异步利用全部可用 GPU。以 skill 形式在编码 agent 中打开使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Brain 规划器驱动的动态优化循环，按剖析结果分配 GPU 时间
- 各模块以契约+验收标准形式组织，方法为可替换的 Markdown skill
- kernel 搜索默认异步运行在所有可用 GPU 上
- 附 Kernel Wiki 与针对特定工作负载/后端的调优技能（GEAK Omni）

## 适用场景

- 在 MI355X 等多 GPU 节点上优化 AgentX 基准的 P90 交互性与吞吐
- 以 agent 会话回放基准同时优化服务策略与 kernel 代码
- 针对特定后端维护并复用 kernel 优化 skill

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: GEAK V5 optimizes LLM serving on AMD Instinct™ GPUs, from request scheduling to the kernels on the critical path. Gi
> L14: **Brain** is the persistent planner. It drives a **dynamic loop**: Brain → Plan → Module → Report → Brain. A **Plan

## 星数曲线

```mermaid
xychart-beta
    title "AMD-AGI/GEAK 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 216 --> 244
    line [218, 219, 220, 222, 223, 224, 225, 226, 229, 232, 233, 235, 236, 237, 238, 239, 241, 242, 242]
```

2026-12-03 218 → 2027-01-01 242（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `96fbcc847e2e` · [字段定义](../../DATASET.md)*

# hcipengm/cogneva

⭐ 37 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/hcipengm/cogneva) · 个人维护 · 中文 README

**分布式多智能体自治系统：数字员工长期自主运行**

以 Rust 编写的分布式多智能体自治系统，自称定位为可 24×7 运行的数字员工基础设施。机制分三层：Meta-bootstrapping 通过 bootstrap.sh 在空白 Linux 机器上自动探测环境、部署 K3s/K8s 并启动网关与 WebUI；Real-autonomy 由事件总线驱动的感知-决策-执行闭环实现目标分解、自组织协作与故障自愈，无预设 DAG；Omni-evolution 观测运行时数据、反思提炼经验，生成代码变更与可热交换的策略工件，经 A/B 评测后原子切换并自动回滚。README 给出 R0–R5 的 RSI 成熟度阶梯并标注自身位于 R4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 shell 命令从空白 Linux 机器完成环境探测、K3s/K8s 自适应部署与自修复
- 事件总线驱动的多 Agent 实时协作，无预设 DAG，故障自动恢复或回滚
- 双轨进化：源码级代码变更 + 运行时可热交换的 JSON 策略工件（append-only 版本、ACTIVE 指针回滚）
- 变更经 git apply --check、cargo test、A/B 统计显著性验证后原子切换

## 适用场景

- 在服务器上长期托管多 Agent 协作任务，设定目标后由系统自行推进
- 让系统根据 GitHub issue/PR 或 API 注入的目标自我迭代代码与策略
- 通过 A2A 协议向系统提交演化意图并流式获取状态

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: Cogneva (pronounced /kɒɡˈneɪvə/), from **Cognition** + **Emerge** + **Nova**, is a **distributed AI multi-agent aut
> L47: - **Execution layer**: `cog-orchestrator`'s **Process** (DAG orchestration) drives `cog-collaboration`'s **Squad** 
> L65: - **External intent / goal input**: humans or other AIs inject requirements, problems, and goals through WebUI, API

## 星数曲线

```mermaid
xychart-beta
    title "hcipengm/cogneva 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-15", "2026-12-02", "2026-12-09"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 37, 37]
```

2026-11-10 36 → 2026-12-09 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `3d68d58468a8` · [字段定义](../../DATASET.md)*

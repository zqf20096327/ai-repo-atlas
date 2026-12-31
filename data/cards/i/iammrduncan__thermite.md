# iammrduncan/thermite

⭐ 130 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/iammrduncan/thermite) · [官网](https://usethermite.com) · 个人维护

**在自有硬件上运行自主 agent 完成优化与研究的 harness**

开源自研究 harness：中央 Control 平面持有账本、调度器、agent 运行时与统计判官，瘦 runner 在自有 Linux/macOS 机器上经 NATS JetStream 执行隔离的构建/测量任务。提供 hill_climb/goal/research 三种 campaign 模式，判官脚本对 agent 只读，晋升经置信区间与隐藏用例把关；同一动作注册表驱动 Web UI、REST API、MCP 与 CLI。采用 Apache-2.0 Open-Core 模式，Pro/Enterprise 插件（多用户、SSO、K8s 扩缩容等）为商业插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 campaign 模式：hill climb、goal 检查门、基于存档来源的 research
- 判官脚本与隐藏用例在 agent 工作区外只读快照，防篡改
- REST/MCP/CLI 共享单一动作注册表，带策略过滤与权限 profile
- Runner 支持 CPU/CUDA CDI 透传与 macOS Metal/MLX 设备探测

## 适用场景

- 让 agent 长时间迭代优化延迟/吞吐/内存等目标指标
- 对自有仓库跑带统计判据的自动化改进 campaign
- 基于可验证的一手来源做技术问题研究与综合

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L5: Thermite is an open-source **autoresearch harness** for long-running engineering, optimization, and evidence-backed 
> L67: |**Hill climb** (`hill_climb`)|Push a target metric (latency, throughput, memory, accuracy) while guard metrics hol
> L69: |**Research** (`research`)|Answer technical questions from archived, verifiable primary sources.|SSRF-safe source f

## 星数曲线

```mermaid
xychart-beta
    title "iammrduncan/thermite 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-14", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 113 --> 131
    line [114, 119, 120, 121, 122, 123, 128, 130]
```

2026-12-02 114 → 2026-12-31 130（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f44882d0ef9f` · [字段定义](../../DATASET.md)*

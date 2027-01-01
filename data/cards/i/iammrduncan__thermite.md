# iammrduncan/thermite

⭐ 131 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/iammrduncan/thermite) · [官网](https://usethermite.com) · 个人维护

**在自有硬件上运行的自主 agent 自动研究/优化 harness**

Thermite 是一个开源 auto-research harness：Control 平面持有账本、调度器、agent 运行时与统计判定器，轻量 runner 通过 NATS JetStream 执行隔离的构建/测量任务；agent 提出改动，独立于 agent 工作区的判定脚本测量并晋升。提供 hill_climb、goal、research 三种 campaign 模式，统一动作注册表支撑 REST API、MCP、CLI 与 Web UI。采用 Apache-2.0 Open-Core 模式，多用户工作区、SSO、K8s 自动扩缩等为商业插件。支持 Linux 一键安装脚本，runner 可加入 Linux 或 macOS Apple Silicon 机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 提改动、agent 不可触碰的判定器测量与晋升的三种 campaign 模式
- REST / MCP / CLI / Web UI 由单一类型化动作注册表驱动
- runner 加入时探测 CPU/CUDA/Metal 设备并支持 WebRTC/Tailscale/WireGuard 插件
- Open-Core：社区插件含 web/notebooks/nats/git-sync，商业插件含 SSO、SIEM 审计、K8s 扩缩

## 适用场景

- 在自有硬件上对延迟、吞吐、内存、准确率等指标做长期优化 campaign
- 对代码库运行带验证门禁的自动化工程任务
- 从可存档、可验证的一手来源回答技术问题

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Thermite is an open-source **autoresearch harness** for long-running engineering, optimization, and evidence-backed 
> L98: Thermite follows an **Apache-2.0 Open-Core** model with strict plugin boundaries — unused or disabled plugins consu

## 星数曲线

```mermaid
xychart-beta
    title "iammrduncan/thermite 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-14", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 132
    line [119, 120, 121, 122, 123, 128, 130, 131]
```

2026-12-03 119 → 2027-01-01 131（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `09535ee39366` · [字段定义](../../DATASET.md)*

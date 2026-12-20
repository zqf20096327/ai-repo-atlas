# tensorlakeai/tensorlake

⭐ 1,056 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/tensorlakeai/tensorlake) · [官网](https://tensorlake.ai) · 组织维护

**面向 agent 开发者的沙箱运行云：跑代码与后台智能体任务**

Tensorlake 是一个面向 agent 构建的沙箱计算基础设施平台：Sandbox API 创建 MicroVM 隔离执行环境，用于运行 agent、工具调用或 LLM 生成的代码。支持亚秒级启动、快照与克隆、空闲挂起/恢复、跨机实时迁移，单个项目可支持最多 500 万个沙箱。提供 Python SDK、TypeScript/Node.js/Rust SDK 及 tl CLI，通过 cloud.tensorlake.ai 平台以 API key 接入；镜像支持基于 Dockerfile 构建的内容寻址（CAS）镜像，并区分 CPU/GPU 沙箱的在线资源调整能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MicroVM 沙箱亚秒级启动，单项目支持最多 500 万个沙箱
- 快照/克隆、空闲自动挂起恢复、跨机实时迁移
- Python/TypeScript/Rust SDK 与 tl CLI 多端接入
- 基于 Dockerfile 的 CAS 镜像按需加载内容，冷启动免整镜像复制

## 适用场景

- 为 agent 提供隔离环境执行 LLM 生成的代码
- 运行需要长时间存续的后台 agent 应用并通过快照保留状态
- 按项目隔离管理多套沙箱上下文与凭证

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: Tensorlake is a compute infrastructure platform for building agents with sandboxes.
> L13: The Sandbox API creates MicroVM sandboxes which you can use to run agents, or use them as an isolated environment f

## 星数曲线

```mermaid
xychart-beta
    title "tensorlakeai/tensorlake 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1045 --> 1057
    line [1046, 1047, 1051, 1052, 1053, 1054, 1055, 1056]
```

2026-11-21 1,046 → 2026-12-20 1,056（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9901e4fcc556` · [字段定义](../../DATASET.md)*

# tensorlakeai/tensorlake

⭐ 1,056 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/tensorlakeai/tensorlake) · [官网](https://tensorlake.ai) · 组织维护

**面向 AI agent 的沙箱云基础设施平台**

Tensorlake 提供基于 MicroVM 的沙箱执行环境，供运行 agent、工具或 LLM 生成代码时使用。能力包括：亚秒级启动、快照与跨机克隆、空闲挂起/恢复、秒级暂停的在线迁移、单项目最高 500 万沙箱；支持近 SSD 性能的块存储文件系统。通过 Python SDK、TypeScript/npm 包与独立的 tl CLI 使用，需注册 cloud.tensorlake.ai 获取 API key；支持 CAS 镜像构建/导入与 Docker 凭证配置。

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

- MicroVM 沙箱亚秒级启动、空闲挂起后亚秒级恢复且保留内存与文件系统状态
- 快照与克隆：任意时刻生成检查点，跨机即时克隆运行中沙箱
- 单项目支持最多 500 万沙箱，支持在线资源调整与秒级暂停迁移
- 提供 Python SDK、TypeScript/npm 包与 tl CLI，支持 CAS 镜像按需加载

## 适用场景

- 为 agent 提供隔离的代码与工具执行环境
- 运行 LLM 生成的代码并做输出截断控制
- 需要状态快照与迁移的长时后台任务
- 大规模并发沙箱场景的代码解释器服务

## 场景标签

 · 领域:AI 基础设施/计算平台

## 证据(README 行号)

> L11: Tensorlake is a compute infrastructure platform for building agents with sandboxes.
> L13: The Sandbox API creates MicroVM sandboxes which you can use to run agents, or use them as an isolated environment f
> L17: Tensorlake Sandboxes provide instant, stateful execution environments for AI agents — spin up millions of sandboxes

## 星数曲线

```mermaid
xychart-beta
    title "tensorlakeai/tensorlake 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1051 --> 1059
    line [1052, 1053, 1054, 1055, 1056, 1057, 1058, 1057, 1056, 1056]
```

2026-12-04 1,052 → 2027-01-02 1,056（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `df3087b932aa` · [字段定义](../../DATASET.md)*

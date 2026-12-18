# tensorlakeai/tensorlake

⭐ 1,054 · Rust · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/tensorlakeai/tensorlake) · [官网](https://tensorlake.ai) · 组织维护

**面向 AI agent 的 MicroVM 沙箱云运行时，供隔离执行工具与代码**

Tensorlake 提供用于构建 agent 的计算基础设施：Sandbox API 创建 MicroVM 沙箱，可运行 agent 或作为运行工具、LLM 生成代码的隔离环境。核心机制包括基于 Lattice 调度器的秒级启动、快照与跨机克隆、空闲挂起/恢复、在线迁移与单项目最高 500 万沙箱；沙箱镜像支持 CAS 按需加载内容与 Dockerfile 构建/导入。产品以云服务形式提供，需在 cloud.tensorlake.ai 注册获取 API key，配套 Python SDK、TypeScript/Rust 接口与独立二进制 `tl` CLI，CLI 不经 PyPI/npm 分发。README 含与其他平台的 SQLite 基准数据。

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

- MicroVM 沙箱支持快照、克隆、挂起/恢复与在线迁移
- CAS 镜像按需加载内容冷启动，GPU 沙箱要求 CAS 镜像
- 提供 Python SDK、npm 包、Rust 接口与独立 `tl` CLI
- 沙箱资源支持在线调整（CPU-only CAS 可改 CPU/内存/磁盘）

## 适用场景

- 为 agent 提供隔离沙箱运行 LLM 生成的代码与工具
- 需要快照与克隆保持 agent 状态跨机迁移的场景
- 通过 CLI/SDK 批量创建和管理沙箱执行环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Tensorlake is a compute infrastructure platform for building agents with sandboxes.
> L13: The Sandbox API creates MicroVM sandboxes which you can use to run agents, or use them as an isolated environment f

## 星数曲线

```mermaid
xychart-beta
    title "tensorlakeai/tensorlake 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-18"]
    y-axis "stars" 1045 --> 1055
    line [1047, 1046, 1047, 1051, 1052, 1053, 1054, 1054]
```

2026-11-19 1,047 → 2026-12-18 1,054（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `45b01fcd5dbf` · [字段定义](../../DATASET.md)*

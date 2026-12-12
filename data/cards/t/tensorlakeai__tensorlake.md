# tensorlakeai/tensorlake

⭐ 1,054 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/tensorlakeai/tensorlake) · [官网](https://tensorlake.ai) · 组织维护

**为 AI agent 提供沙箱执行的 serverless 基础设施平台**

Tensorlake 提供基于 MicroVM 的沙箱计算平台，供运行 agent、执行工具调用或 LLM 生成代码时作为隔离环境使用。能力包括亚秒级启动、快照与跨机克隆、空闲自动挂起/恢复、在线迁移、单项目最高 500 万沙箱，以及近 SSD 性能的块存储文件系统。通过 Python/TypeScript/Rust SDK 与独立二进制 CLI（tl）接入，支持 CAS 镜像构建、导入、构建操作管理与注册表凭证配置。使用需在 cloud.tensorlake.ai 注册并获取 API key，属云服务，不支持任意 Docker 镜像引用。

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

- MicroVM 沙箱亚秒级启动，单项目支持最高 500 万沙箱
- 快照/克隆、空闲挂起恢复与跨机在线迁移
- CPU-only CAS 沙箱支持 CPU、内存、根盘在线调整，GPU 沙箱支持根盘扩容
- 提供 Python/TypeScript/Rust SDK 与独立 CLI（tl）双入口

## 适用场景

- 为 agent 应用托管代码执行沙箱环境
- 隔离运行 LLM 生成的代码与工具调用
- 构建需要持久化文件系统与状态恢复的后台 agent 任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Tensorlake is a compute infrastructure platform for building agents with sandboxes.
> L13: The Sandbox API creates MicroVM sandboxes which you can use to run agents, or use them as an isolated environment f

## 星数曲线

```mermaid
xychart-beta
    title "tensorlakeai/tensorlake 星数(近 10 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 1043 --> 1055
    line [1044, 1046, 1047, 1046, 1047, 1051, 1052, 1053, 1054, 1054]
```

2026-11-13 1,044 → 2026-12-12 1,054（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `e932234a1beb` · [字段定义](../../DATASET.md)*

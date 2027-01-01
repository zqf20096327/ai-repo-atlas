# retospect/precis-mcp

⭐ 15 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/retospect/precis-mcp) · [官网](https://pypi.org/project/precis-mcp/) · 个人维护

**面向运维者的 worker 服务主机：任务队列与记忆的部署与检查工具**

10.x 版本以主机包形式提供 Memory（记忆/todo/待办树）与共享任务队列，Linux 或 macOS 机器上的单个 worker 进程按机器分配运行所选服务（如 derive、wake_runner、本地模型 worker）。提供 precis CLI 检查安装状态（status/doctor）、提交并轮询 LLM 任务（llm-task）、以及 port 子命令做 PostgreSQL 复制库的迁移校验；支持 Docker 构建 worker/serve/embedder 镜像，embedder 目标安装本地嵌入栈。部署依赖固定的 Python 3.13、uv 与 wheelhouse 暂存流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- precis status/doctor 以 JSON 输出安装版本、队列开关与 worker 分配的健康检查
- llm-task 子命令提交/查询 LLM 任务，支持 --key 去重与多 worker 认领
- Docker worker 镜像可在 --network none 下离线校验服务分配
- 通过 PRECIS_CORE_KINDS 等环境变量控制内容类型与自动迁移

## 适用场景

- 在多台 Linux/macOS 主机上分派 worker 服务并检查队列健康
- 离线环境下用容器镜像验证 worker 的服务选择
- 在复制的 PostgreSQL 数据库上校验并迁移记忆数据
- 提交短提示任务并查询 worker 的执行结果

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L93: precis serve
> L105: Use Python 3.13, uv and Docker with the repository's test image.

## 星数曲线

```mermaid
xychart-beta
    title "retospect/precis-mcp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-19", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `128543b21040` · [字段定义](../../DATASET.md)*

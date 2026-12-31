# ndif-team/ndif

⭐ 50 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ndif-team/ndif) · 组织维护

**nnsight 的远程深度推理服务端：研究者在大模型上运行干预实验**

NDIF 是 nnsight 客户端的服务端后端：接收用户提交的干预代码（hook、捕获、编辑、生成），在共享 GPU 集群的大模型上执行，供研究者在自有硬件装不下的大模型上做实验。提供三种部署路径（单容器镜像、Docker Compose 开发栈、PyPI 源码），组件含 API、Ray、Redis、RustFS、Postgres 与遥测栈。默认无认证、未标注请求按可信处理，README 明确说明进程隔离不构成安全边界；torch 需按 CUDA 驱动先自行安装。MIT 许可，由 Northeastern University 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行用户提交的干预代码：hooks、捕获、编辑、生成
- 三种部署路径：docker run、Docker Compose、pip 安装
- API/Ray/Redis/RustFS/Postgres 的服务化架构与仪表盘
- 提供 LLM agent 接入方式：Claude Code skills 与 Context7 MCP

## 适用场景

- 在本地硬件装不下的大模型上运行 nnsight 干预实验
- 自托管一套远程深度推理服务端
- 为团队维护共享 GPU 集群上的多模型部署

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **NDIF** is the server backend for **nnsight**. It runs
> L9: large models on a shared GPU cluster. Researchers point nnsight at an NDIF
> L126: |`ray`|GPU node|Loads models and runs the traced blocks (plain detached Ray actors — NDIF does not use Ray Serve).

## 星数曲线

```mermaid
xychart-beta
    title "ndif-team/ndif 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-31"]
    y-axis "stars" 49 --> 52
    line [51, 50, 50]
```

2026-12-01 51 → 2026-12-31 50（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e45c8768b6a8` · [字段定义](../../DATASET.md)*

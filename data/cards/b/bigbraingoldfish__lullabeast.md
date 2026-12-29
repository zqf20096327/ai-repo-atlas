# bigbraingoldfish/lullabeast

⭐ 16 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bigbraingoldfish/lullabeast) · [官网](https://lullabeast.ai) · 个人维护

**用本地/低价开源模型跑多 Agent 流水线生成可用 MVP 的工具**

Lullabeast 是单人开发的开源多 Agent 流水线：用户用自然语言描述想法，由 planner、executor、reviewer 等 Agent 在真实 git 仓库中分阶段构建并测试应用。每个阶段由纯 Python 门禁检查（测试存在且通过、文件删除须声明、超时重试），卡住的阶段会停止并交给用户处理。运行方式模型无关：可经 OpenRouter 用云模型、在本地 GPU 用 llama.cpp/Qwen 等，或混合使用。通过 Docker Compose 部署，带仪表盘管理队列、成本与监控；README 自述为 Beta、单机单用户工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- planner/executor/reviewer 多 Agent 分阶段流水线，每阶段有 Python 门禁与成本记录
- 模型无关：OpenRouter 云模型、本地 llama.cpp/Qwen 或云本混合三种模式
- Docker 镜像内置 OpenClaw、Python、Node、Chromium，仪表盘管理项目队列与成本
- 带示例构建记录：阶段数、时长、模型费用与隐藏测试通过数逐项列出

## 适用场景

- 把一个产品想法交给流水线生成带测试的应用原型
- 用本地开源权重模型低成本批量产出小型 Web 应用
- 观察每个阶段的成本与门禁拦截记录以调优模型分配

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L12: Lullabeast is an open-source pipeline, built by one person, that gets real, tested apps out of local and cheap open
> L75: One orchestrator runs this loop and owns git: it commits and merges each phase the reviewer passes. The agents them

## 星数曲线

```mermaid
xychart-beta
    title "bigbraingoldfish/lullabeast 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39456d5d4cc5` · [字段定义](../../DATASET.md)*

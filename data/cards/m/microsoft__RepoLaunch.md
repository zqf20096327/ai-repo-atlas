# microsoft/RepoLaunch

⭐ 312 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/microsoft/RepoLaunch) · [官网](https://repolaunch.github.io/) · 组织维护

**为 coding agent 自动构建仓库运行与测试环境的工具**

RepoLaunch 给定仓库与 commit，在容器中构建项目并产出可复用的 Docker 镜像、重建命令与测试命令解析器，使 agent 在每次修改后重跑测试。支持 C/C++/Python/Java/Go/Rust 等多语言与 Linux/Android/Windows 平台，经 LiteLLM 接入各家 LLM 并支持本地部署；采用纯文本 Thought-Action 格式以兼容较小的开源模型。通过 pip 安装，依赖 Git 与 Docker，另提供 SWE 任务数据集自动创建流程。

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

- 给定仓库与 commit 产出 Docker 镜像、重建命令与测试解析器
- 支持 9 种编程语言与 Linux/Android/Windows 平台
- 经 LiteLLM 接入主流 LLM 提供商并支持本地部署
- memory-aware 方案复用构建结果，跨 commit 节省 API 成本与镜像存储

## 适用场景

- 为 SWE-bench 类基准自动创建可执行的软件工程任务
- 为 coding agent 的 agentic 训练（SFT/RL）批量构建环境
- 让 agent 在编辑后自动重建并重跑仓库测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L42: RepoLaunch is the **first** agentic SWE tool for repository build and test management across programming languages 
> L83: So far the major contribution of RepoLaunch is to build execution environment for SWE-bench-Live, where the creatio
> L65: RepoLaunch now uses LiteLLM to:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/RepoLaunch 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 202 --> 322
    line [216, 217, 212, 232, 260, 290, 312]
```

2026-12-14 216 → 2026-12-22 312（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `d65b010315cf` · [字段定义](../../DATASET.md)*

# microsoft/RepoLaunch

⭐ 316 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/RepoLaunch) · [官网](https://repolaunch.github.io/) · 组织维护

**为 coding agent 自动构建仓库环境并运行测试的工具**

微软「编码代理环境工程」三部曲第一部分：给定仓库与 commit，产出含依赖的 Docker 镜像与 Dockerfile 重建信息、容器内重建命令、测试命令及结果解析器（支持单测定位）。支持 C/C++/C#/Python/Java/JS-TS/Go/Rust 等语言与 Linux/Android/Windows 平台。通过 LiteLLM 接入多家 LLM 提供商，支持本地部署用于 RFT/RL 训练。Python 3.12+ 运行，需 Git 与 Docker。已用于构建 SWE-bench-Live 数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 给定仓库与 commit 产出 Docker 镜像、重建命令、测试命令与结果解析器
- 支持 8+ 语言（C/C++/Python/Java/Go/Rust 等）与 Linux/Android/Windows 平台
- 经 LiteLLM 兼容多家 LLM 提供商，支持本地 LLM 部署用于 RFT/RL
- memory-aware 方案复用构建结果，跨 commit 复测节省 LM API 成本与镜像存储

## 适用场景

- 为 SWE-bench 类基准自动化生成可执行任务环境
- 为代码模型的 agentic RL/SFT 训练批量构建仓库环境
- 让 coding agent 在可复用环境中反复构建与测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Build a repository, run its tests, and reuse the environment after every edit.
> L42: RepoLaunch is the **first** agentic SWE tool for repository build and test management across programming languages 
> L65: RepoLaunch now uses LiteLLM to:

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/RepoLaunch 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 202 --> 326
    line [216, 217, 212, 232, 260, 290, 312, 313, 315, 316, 316]
```

2026-12-14 216 → 2027-01-01 316（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `231607a23ceb` · [字段定义](../../DATASET.md)*

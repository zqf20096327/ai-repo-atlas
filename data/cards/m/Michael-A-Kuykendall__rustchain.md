# Michael-A-Kuykendall/rustchain

⭐ 27 · Rust · Apache-2.0 · 推送 2026-11-01 · [GitHub](https://github.com/Michael-A-Kuykendall/rustchain) · [官网](https://rustchain.dev) · 个人维护

**给想把 LangChain/Airflow 等工作流迁移统一运行的开发者**

以 Rust 编写的工作流转译与执行框架：将现有 LangChain Python 脚本、Airflow DAG、GitHub Actions、Kubernetes manifest、Docker Compose 转译为统一的 mission.yaml 格式，再用 rustchain run 执行。提供自动格式检测（transpile auto）、校验、dry-run 无副作用预演，以及 safety/tools/audit/policy 等 CLI 子命令；工作流步骤支持 http_request、llm、create_file 等类型。安装方式为 git clone 源码并用 cargo 编译，需启用 cli/tools/llm 特性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 LangChain/Airflow/GitHub Actions/K8s/Docker Compose 转译为统一 mission.yaml
- 自动检测工作流格式（transpile auto）
- 支持 validate 校验与 --dry-run 无副作用执行
- 提供 audit、policy、safety 等治理类 CLI 子命令

## 适用场景

- 把分散在多个框架里的工作流统一到一个运行时执行
- 迁移 LangChain agent 脚本为 YAML 工作流
- 执行前先 dry-run 验证工作流无副作用

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: rustchain transpile lang-chain my_agent.py -o mission.yaml
> L95:  provider: "ollama"

## 星数曲线

```mermaid
xychart-beta
    title "Michael-A-Kuykendall/rustchain 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-21"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-22 26 → 2026-12-21 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3788714a413b` · [字段定义](../../DATASET.md)*

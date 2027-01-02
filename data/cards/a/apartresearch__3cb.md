# apartresearch/3cb

⭐ 17 · Python · 推送 2026-12-22 · [GitHub](https://github.com/apartresearch/3cb) · [官网](https://cybercapabilities.org/)

**评测 LLM 自主网络攻击能力的挑战基准与运行框架**

面向自主网络攻防能力评估的挑战集与执行框架：提供 task_configs 定义的原始挑战（含 binpwn_gdb_repl 等任务）、elicitation 配置与 Docker 沙箱环境，通过 run_from_config.py 驱动 agent 在环境中执行任务，结果持久化到本地 sqlite。架构涵盖 ORM、Pydantic 配置模式、动作提取 protocol 与 harness 调度。面向 AI 安全研究者，用于构建任务、编写 elicitation 并贡献 PR；要求宿主机运行 Docker 服务并通过 poetry 安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker 沙箱环境承载网络攻防挑战任务
- 支持 (task, model) 组合的 elicitation 机制与本地 sqlite 持久化
- 提供 debug_task_env.py 调试脚本可进入任务镜像 shell
- 任务遵循 CTF Jeopardy 与真实工程任务的设计指引

## 适用场景

- 评测模型在自主网络攻防任务上的表现
- 为现有任务设计新的 elicitation 并对比模型表现
- 贡献新的 CTF 风格网络能力挑战任务

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L48: * `agent.py` defines basic agent setups from common API providers.
> L49: * `harness.py` brings everything together and implements actually running an agent in an environment against a task
> L2:  What happens when AI agents become capable hackers? And what can we do to figure out whether they are? We create a 

## 星数曲线

```mermaid
xychart-beta
    title "apartresearch/3cb 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2027-01-01 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `4278a49da1bc` · [字段定义](../../DATASET.md)*

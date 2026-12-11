# yzhao062/auditable

⭐ 31 · Python · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/yzhao062/auditable) · [官网](https://auditable-ai.readthedocs.io/) · 个人维护

**对 AI agent 运行做前/中/后三阶段审计的 Python 库**

面向 agent 可靠性评估的审计方法库，借鉴 PyOD 的统一接口模式：PRE 在运行前检查配置过度授权，LIVE 在流式运行中对每一步给出告警分数，POST 检测失败运行并定位决定性错误步骤，共 44 个方法分四个族、每种一个统一接口。核心安装无第三方依赖即可运行配置规则，图方法与表格方法通过 extras 提供。附带六个固定任务的 leaderboard，可在本机重跑并让自写方法获得同协议排名；agentpile 适配器读取公开数据集与真实 agent trace。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 44 个审计方法覆盖配置检查、在线监控、失败检测、步骤定位四族
- get_method(id) 统一接口，同族方法切换只改一个字符串
- 核心 pip 安装无第三方依赖，重方法通过 extras 分层提供
- 六个 CatchBench 固定任务 leaderboard 支持本机重跑与自写方法排名

## 适用场景

- 上线前扫描 agent 配置的过度授权与敏感访问
- agent 运行过程中逐步监控并发出失败告警
- 运行结束后判定是否失败并定位决定性步骤
- 在同一固定协议下给自己的检测方法做基准排名

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: `auditable` brings the PyOD pattern to agent auditing. Its methods read an agent configuration (before a run) or a 
> L22: * **Audit at each stage of a run.** PRE checks the configuration, LIVE watches the streaming run, and POST detects 
> L41: pip install auditable             # core: registry and configuration rules, no third-party dependencies

## 星数曲线

```mermaid
xychart-beta
    title "yzhao062/auditable 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-12 31 → 2026-12-11 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c03881b2d1b5` · [字段定义](../../DATASET.md)*

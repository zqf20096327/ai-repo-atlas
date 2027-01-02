# newmoon-ai/loom

⭐ 10 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/newmoon-ai/loom) · [官网](https://newmoonai.org/#projects) · 组织维护 · 中文 README

**面向 agent 数据管线的可验证编程任务合成与复放系统**

LOOM 是一个编程任务数据系统：基于开源环境构建器 Repo2Env 生成的多语言 Docker 超集环境，通过 Author 与 Reviewer 双 agent 五阶段闭环（Intake→Design review→Package→Verify→Sign off）合成任务，经控制组与防作弊门校验后导出标准 Harbor 任务包，支持 docker load 加载、离线复放与无需调用模型的独立验证。已适配 bug 修复、特性开发、重构、迁移、测试工程等 10 条管线，共 1,620 个任务、542 个源仓库；部分任务与轨迹发布在 Hugging Face 与 ModelScope。运行要求 Linux amd64、Python 3.11+、Docker 与 Harbor。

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

- 10 条任务管线复用同一调度器与状态机（loomd.py）
- 双 agent 五阶段闭环，版本变更触发重新冻结与验证
- 任务以标准 Harbor 目录打包，支持离线同提交复放验证
- 已发布任务数据镜像至 Hugging Face 与 ModelScope

## 适用场景

- 为 coding agent 合成可验证的训练/评测任务
- 用 Harbor 对已有 agent 在任务包上做复放与评分
- 以适配器机制扩展新任务类型或对齐基准范式

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L7: While building multiple Agent data pipelines, we found that most of the workflow is similar and reusable. Building s
> L9: To that end, we propose **LOOM**, a general data system design for verifiable environments that scales out new categ
> L38: - **Shared data infrastructure**: Every task type reuses the same scheduler and state machine (`loomd.py`), contain

## 星数曲线

```mermaid
xychart-beta
    title "newmoon-ai/loom 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2027-01-01 9 → 2027-01-02 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `fa4324cc3f99` · [字段定义](../../DATASET.md)*

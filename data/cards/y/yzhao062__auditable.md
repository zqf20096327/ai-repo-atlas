# yzhao062/auditable

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/yzhao062/auditable) · [官网](https://auditable-ai.readthedocs.io/) · 个人维护

**AI agent 运行审计库：事前/事中/事后检测与定位错误**

沿 PyOD 模式构建的 agent 审计工具库，将 44 个方法组织为 PRE/LIVE/POST 三阶段四族：配置权限检查、流式运行报警、运行级失败检测、步骤级错误定位。统一接口 get_method(id) 创建任意方法，六个 CatchBench 排行榜在固定总体、指标与协议下对方法排名。核心安装无第三方依赖，重量方法（表格/图检测）通过 extras 安装，图方法需先装 torch 与 pyg-lib。面向构建或研究 agent 可靠性的开发者与科研人员。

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

- 44 个方法覆盖 PRE 配置检查、LIVE 流式监控、POST 失败检测与步骤定位
- 六个固定任务的排行榜（python -m auditable.bench）支持同协议方法对比
- agentpile 适配器将公开数据集与 trace 文件转为可审计输入
- 核心 pip install 零第三方依赖，方法族间切换只改一个字符串

## 适用场景

- 在 agent 运行前检查配置是否存在过度权限
- 在流式运行过程中逐步输出报警分数
- 对失败 run 定位关键错误步骤
- 在本地复跑 CatchBench 排行榜评估自己的方法

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: `auditable` brings the PyOD pattern to agent auditing. Its methods read an agent configuration (before a run) or a 
> L22: * **Audit at each stage of a run.** PRE checks the configuration, LIVE watches the streaming run, and POST detects 
> L162: |LLM backend|`auditable.llm.OpenAICompatibleBackend`|Reach an OpenAI-compatible endpoint with the standard library

## 星数曲线

```mermaid
xychart-beta
    title "yzhao062/auditable 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-30 31 → 2026-12-29 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `19395c855d07` · [字段定义](../../DATASET.md)*

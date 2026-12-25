# Tracer-Cloud/opensre

⭐ 18,457 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Tracer-Cloud/opensre) · [官网](https://opensre.com) · 组织维护

**CI/CD 故障排查 agent：读取失败日志、定位原因并推送修复**

OpenSRE 是一个 CLI 形式的开源 CI/CD 可靠性 agent：CI 运行失败时读取失败检查与日志、近期提交与部署记录，通过工具调用循环验证假设，区分 CI 侧故障与代码侧故障，并将修复推送到 PR 分支供人工审核；也可接入可观测性与基础设施工具排查生产事件。支持交互式 REPL、headless CLI 与 Python API 三种调用方式，可自托管并使用自有模型，发布状态为 public alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取失败运行、测试假设并推送修复到 PR 分支供审核
- 交互式 REPL、headless CLI 与 Python API 三种使用方式
- 支持自托管与自有模型，外部 LLM 调用前可选掩码敏感标识符
- 接入 60+ 工具：可观测性、基础设施、数据库与事件管理

## 适用场景

- CI 变红后自动调查原因并生成待审核修复
- 以自然语言描述生产事件并让 agent 关联日志、指标与部署历史
- 统计 CI 失败率与 main 分支保持红色的时长
- 将告警路由给 agent 并把摘要回发到 Slack/PagerDuty/Telegram

## 场景标签

 · 领域:DevOps/CI-CD 可靠性

## 证据(README 行号)

> L3:  OpenSRE: The open-source agent for CI/CD reliability
> L5:  Your CI tells you it broke, but not why or how to fix it. OpenSRE is a CLI agent that reads the failed run, traces 
> L70: When CI goes red, it tells you _that_ something failed, not _why_ or how to fix it. Under deadline pressure, teams 

## 星数曲线

```mermaid
xychart-beta
    title "Tracer-Cloud/opensre 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 15207 --> 18752
    line [15502, 15800, 16111, 16393, 16684, 17078, 17477, 17923, 18212, 18245, 18268, 18313, 18353, 18360, 18365, 18368, 18378, 18395, 18408, 18422, 18430, 18436, 18444, 18450, 18449, 18454, 18457]
```

2026-11-26 15,502 → 2026-12-25 18,457（+2,955）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `724c0b5f62e9` · [字段定义](../../DATASET.md)*

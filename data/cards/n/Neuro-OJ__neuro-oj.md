# Neuro-OJ/neuro-oj

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Neuro-OJ/neuro-oj) · [官网](https://neuro-oj.icu) · 组织维护 · 中文 README

**面向 AI 竞赛与认证的在线评测平台**

Neuro OJ 是一个开源在线评测平台，覆盖注册、做题、提交、评测全流程，支持客观题、代码题、LLM 工程题与类 Kaggle 的产物提交评测。区别于传统 OJ 的 stdin/stdout 比对，题目通过 evaluator 调用用户实现的函数完成评分；用户代码与评测代码在双 Docker 容器沙箱中隔离运行。还提供统一管理 Provider、凭据、限流与用量审计的 LLM 调用网关。部署方式为单机 Docker Compose，README 声明处于开发阶段、未经生产验证，不应用于正式比赛。适用于 LMCC 备考、AI 认证选拔、课程实训与模型评测竞赛。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- evaluator 函数调用型评测，支持客观题、代码题、LLM 工程题与产物提交题
- 双容器安全沙箱：Solution 关闭网络，Evaluator 可配置联网并受资源限制
- LLM 调用网关统一管理 Provider、凭据、限流与用量审计
- 题目草稿→不可变版本发布，按有效版本策略计算成绩，支持批量重测

## 适用场景

- 备考与模拟 LMCC 等 AI 认证考试
- 举办模型评测或 AI 工程类竞赛
- 学校课程实训与作业评测
- 组织 AI 人才认证与选拔测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  面向 AI 领域认证与竞赛的开源在线评测平台
> L34: - **函数调用型评测**：由 evaluator
> L40: - **LLM 调用网关**：统一管理 Provider、访问凭据、限流与用量审计。

## 星数曲线

```mermaid
xychart-beta
    title "Neuro-OJ/neuro-oj 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-21 25 → 2026-12-20 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cf380d27919f` · [字段定义](../../DATASET.md)*

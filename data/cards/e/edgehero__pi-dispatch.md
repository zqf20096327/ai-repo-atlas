# edgehero/pi-dispatch

⭐ 202 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/edgehero/pi-dispatch) · 组织维护

**在后台同时运行多个 AI 编码代理的自托管调度器**

pi-dispatch 在用户自己的电脑或服务器上后台运行 pi 编码代理，将工作模式从逐字陪同单个代理扩展为看管一组代理：任务由计划、issue 标签或评论触发，每个任务在一次性密封容器中执行，超出预设消费上限即拒绝，第二个代理可复核变更，GitHub/GitLab 项目默认止于提议变更、由人决定是否合并。提供单一网页控制台查看进度、回答代理提问与统计 Zero touch 指标；设置需 Mac 或 Linux 的浏览器引导，Windows 需用令牌登录。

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

- 每个任务在一次性密封 Docker 或 Podman 容器中运行，结束后丢弃
- 消费上限前置检查：超限任务在花费发生前被拒绝
- 三档参与度：in loop 监督、near loop 代理停下提问、out of loop 触发自动运行并由第二个代理复核
- 单一网页控制台汇总所有任务的实时状态与 Zero touch 统计

## 适用场景

- 给 issue 打标签后自动触发修复任务
- 按计划（如每晚三点）批量整理代码
- 让人工只复核经过 AI 复核的变更提议

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: work: **dark engineering**. It runs the pi coding agent for you in the background, on
> L19: a sealed box that is thrown away afterwards, stops at the spending limit you set, and shows up live on one web page
> L24: It is free and open source. You pay your AI provider for what the agent uses, or use a subscription you already hav

## 星数曲线

```mermaid
xychart-beta
    title "edgehero/pi-dispatch 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 186 --> 204
    line [187, 195, 196, 197, 196, 197, 198, 199, 200, 201, 202, 203, 202, 202]
```

2026-11-07 187 → 2026-12-07 202（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ceea875d5cea` · [字段定义](../../DATASET.md)*

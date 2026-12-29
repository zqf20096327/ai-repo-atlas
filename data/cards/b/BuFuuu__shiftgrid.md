# BuFuuu/shiftgrid

⭐ 53 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BuFuuu/shiftgrid) · [官网](https://blog.shiftgrid.net/) · 个人维护

**渗透测试 agent 的协作 harness：管 scope、流程与可追溯记录**

纯 Python 应用的 agentic pentesting harness，带人工监督：用户把 agent 指向 shiftGRID 的本地 API，agent 按 workflow.json 定义的阶段与检查清单推进测试。本地运行两个端口——给人类的 Web UI 与给 agent 的 API（OpenAPI 规范）；观察记录（≤200 词）、时间戳命令日志与 findings 提供过程透明性。支持多 agent 并行，planner/worker 角色分工，可注册其他模型作 oracle 做二次判断。无数据库、无外部服务，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 经 API 认领步骤（focused 状态）避免重复工作，提交带观察与命令日志
- workflow.json 定义阶段化流程，checklist 与 endpoint 状态机防止漏测
- planner/worker 角色分离，planner 不接触工具输出以保持上下文
- Oracle 机制：独立提示咨询其他模型做二次判断并全程记录

## 适用场景

- 让 agent 按专业渗透测试流程对指定 scope 执行检查清单
- 多人/多 agent 协作测试同一项目且可审计每条命令
- 切换不同模型/agent 继续同一测试项目

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L10: An open-source **harness** for agentic pentesting with human oversight. You point your agent (or agents) at shiftGR
> L55: shiftGRID runs on two local ports: a web UI for the human operator and an API for agents. Agents start at `/api/v1/

## 星数曲线

```mermaid
xychart-beta
    title "BuFuuu/shiftgrid 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-29"]
    y-axis "stars" 45 --> 54
    line [46, 48, 50, 52, 53, 53]
```

2026-12-13 46 → 2026-12-29 53（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `10afca51f7a0` · [字段定义](../../DATASET.md)*

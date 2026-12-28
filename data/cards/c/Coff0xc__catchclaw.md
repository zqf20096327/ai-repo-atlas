# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护 · 中文 README

**企业级 AI agent 风险工作台：审计暴露面、授权与修复有效性**

以 Go 实现的本地工作台，为每个 AI 部署（如 MCP 服务）建立案例档案：审查运行版本与业务检查、分配待办、追踪回滚后哪些案例重新打开；可回放工具调用的授权链、执行记录与独立业务回执，核对 agent 是否越权、模型或工具变更影响哪些任务。默认本地内存会话，练习用合成数据；提供 CI ZIP 包、源码运行与单文件 HTML 查看器三种入口，另有独立的 runtime 服务接收事件源导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按部署建案例，追踪升级、回滚与案例重开
- 回放工具调用的授权、执行记录与独立业务回执
- AI 安全验收：对比组件清单、策略与导入评测的本地重算
- 本地循环回送 Go 服务运行，支持离线审查与调度检查

## 适用场景

- 排查哪几个 MCP 部署仍运行受影响版本、谁负责升级
- 核查 agent 是否超出授权额度或权限范围
- 发布评审中核验 AI 安全声明是否有证据支撑

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Find out which AI deployments need a fix, who owns them and whether the fix held.**
> L53: The English and Simplified Chinese workbench runs locally with a Go decision engine. Its exercises use synthetic da
> L69: ## AI security acceptance

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/catchclaw 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-21", "2026-12-28"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-29 33 → 2026-12-28 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0223d11ea76e` · [字段定义](../../DATASET.md)*

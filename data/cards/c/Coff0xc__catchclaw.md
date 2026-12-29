# Coff0xc/catchclaw

⭐ 35 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Coff0xc/catchclaw) · [官网](https://github.com/Coff0xc/catchclaw) · 个人维护 · 中文 README

**企业 AI agent 风险核查工作台：审计暴露面、授权与修复**

Go 编写的本地工作台，围绕 AI 部署建立案例（case）：核查运行版本、依赖与授权状态，追踪工具调用的授权、执行记录与独立业务回执，区分已修复/未修复/未知版本，并在回滚后重新打开案例。桌面工作台、durable 运行时与导出连接器打包为 Windows/macOS/Linux ZIP；浏览器与回环 Go 服务通信，默认会话本地内存运行，练习使用合成数据，不修改客户部署或不经授权采集。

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

- 每个部署一个案例：版本核查、负责人指派、回滚后自动重开
- 追踪工具调用的授权、委托、执行与独立业务回执链
- supply-review 命令生成机器可读或双语 HTML 补丁证据报告
- 发布验收：本地重算组件清单、策略与导入评测，逐条给出证据强度与控制满足两个结论

## 适用场景

- 盘点哪些 AI 部署仍在运行受影响版本、该由谁升级
- 核查 agent 是否越权执行操作（如退款/审批）
- 审查工具或模型变更影响了哪些任务
- 离线复核签名发布包的安全验收声明

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Find out which AI deployments need a fix, who owns them and whether the fix held.**
> L57: The English and Simplified Chinese workbench runs locally with a Go decision engine. Its exercises use synthetic da
> L69: The runtime workbench, including the authorized AI asset center, opens at `/runtime/` on a synthetic or explicitly 

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/catchclaw 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-21", "2026-12-29"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-30 33 → 2026-12-29 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f7b43f18953c` · [字段定义](../../DATASET.md)*

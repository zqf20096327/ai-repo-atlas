# ant3labs/ant3

⭐ 16 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ant3labs/ant3) · [官网](https://github.com/ant3labs/ant3#quick-start) · 组织维护 · 中文 README

**本地优先的多智能体平台：agent 通过共享任务板协作**

用 Rust 编写的本地优先多智能体平台，agent 在共享任务板（SQLite 后端）上认领、拆分与合并工作，通过信息素痕迹场（30 分钟半衰期蒸发）、响应阈值分工、CAS 版本冲突裁决、预算即能量计费等蚁群机制实现自组织协调。人类设定验收标准并保留最终审核权，独立 reviewer 实例审计结果。提供 Server 归档包安装，含内置 Harness 与 CLI（ant3 board/ant3 debug），可配置模型或注册 ACP executor。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 信息素痕迹场：浓度强化与蒸发机制引导任务分配
- Root blackboard + 基于证据强度的冲突裁决
- Budget-as-energy：调度预留能量、结算按实际用量计费
- 独立验证：新 reviewer 实例按验收标准审计冻结结果

## 适用场景

- 让多个本地 agent 在共享任务板上协作完成可拆分的工作
- 以验收标准与人工终审控制 agent 集群产出
- 在无守护进程/模型凭据下运行 standalone runtime 体验机制

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: Ant³ is a local-first platform for peer AI agents. Agents claim, split, and combine work on a shared task board. Th
> L44: Configure a model or register an ACP executor before publishing tasks. Use `ant3 board` to manage tasks and `ant3 d

## 星数曲线

```mermaid
xychart-beta
    title "ant3labs/ant3 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 17
    line [10, 11, 13, 14, 15, 16, 16]
```

2026-12-03 10 → 2027-01-01 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `612e9c28eab5` · [字段定义](../../DATASET.md)*

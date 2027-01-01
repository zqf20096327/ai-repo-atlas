# mxsm/iEvolve

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mxsm/iEvolve) · 个人维护

**本地优先、带持久记忆与自演化的 AI 编码 agent harness**

iEvolve 是一个本地优先的 agent harness，自带执行内核，可读取代码、规划、编辑并运行测试，也可把任务交给 DSH、Codex 或 Pi 执行并在接受前验证结果。核心机制包括长期记忆、自我反思、把成功修复固化为可复用能力包，以及对能力包在隔离会话中的评估、审批与回滚。学习功能可选且默认关闭；内核默认只读。提供终端 CLI、桌面 shell 与 Windows 安装包，会话历史 30 天过期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久记忆与自我反思：跨会话保留项目决策、偏好与证据
- 能力包机制：从成功修复生成可复用包，经评估/审批/确认三步激活
- 可配置 DSH、Codex 或 Pi 作为外部执行者，结果在接受前验证
- 本地优先：记忆留在设备，可查看、更正或删除

## 适用场景

- 让 agent 跨会话记住项目决策以减少重复纠正
- 把已验证的修复步骤固化为团队可复用的能力包
- 在只读模式下审查 agent 的计划与 diff 后再放行写入

## 场景标签

`Agent 记忆` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: iEvolve is a complete agent harness in its own right, the same kind of tool as Claude Code or Codex. It has its own 
> L15: > **Project status** · You can build the execution kernel and terminal client from source. With optional learning, 

## 星数曲线

```mermaid
xychart-beta
    title "mxsm/iEvolve 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d3894d4526b4` · [字段定义](../../DATASET.md)*

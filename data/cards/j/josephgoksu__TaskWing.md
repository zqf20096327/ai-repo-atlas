# josephgoksu/TaskWing

⭐ 90 · Go · AGPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/josephgoksu/TaskWing) · [官网](https://taskwing.app) · 个人维护

**给开发者的编码 agent 编排工具：多 agent 并行产出已测 PR**

单二进制 Go CLI 的编码 agent 编排层：lead agent 把任务拆成互不共享文件的子任务，每个子任务由一个 agent 在独立沙箱中并行构建；一个独立会话预先写出隐藏测试（lead 与 worker 不可见），在干净沙箱中对合并结果运行，最终输出一个 draft PR。引擎自身不含模型代码、不持 API key，通过 Box 和 Agent 两个适配器接入用户已有的 agent CLI 与沙箱。当前沙箱支持 boat 与本地模式，agent 实测路径为 Claude Code，其余标为未在真实运行中验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- lead 拆分任务、每子任务一个独立沙箱 agent 并行构建，合并为一个 draft PR
- 隐藏考试机制：测试先行写入并对 agent 不可见，在干净沙箱验证合并结果
- 通过 Box/Agent 适配器接入用户已有的 agent CLI 与沙箱，引擎自身不调用模型
- 提供 JSON 行协议（taskwing engine --json）供脚本、CI 与编辑器驱动

## 适用场景

- 把一个大任务交给多个并行 agent 而不让它们互相冲突
- 在合并前用预先写好的隐藏测试验证 agent 产出
- 用现有 Claude Code 订阅在不新增 API key 的情况下编排 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L35: |**Orchestrates your agents**|Your coding agent plans the task. TaskWing starts one agent session per piece, then c
> L48: - **Your agent, your subscription.** The engine has no model code and no API key of its own. The lead is your own c
> L49: - **Plugs into what you have.** Bring your sandbox provider and your agent CLIs. TaskWing connects them through two

## 星数曲线

```mermaid
xychart-beta
    title "josephgoksu/TaskWing 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-01"]
    y-axis "stars" 87 --> 91
    line [89, 88, 89, 90, 90]
```

2026-10-29 89 → 2026-12-01 90（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ea39e49875d5` · [字段定义](../../DATASET.md)*

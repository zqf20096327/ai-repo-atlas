# ChrisVip001/Jeeves

⭐ 112 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**本地 Rust agent 工作台：编码、提醒与任务交接内核**

基于 Rust 引擎的本地 agent 工作台，包含三个能力面：Workbench 编码工作区（执行命令、展示 diff、运行测试）、Commitments 后续提醒（本地收件箱按修订时间送达）、Handoff 模拟器（回执核验，物理操作被禁用）。内核接收模型与环境，一次决策可请求多个调用并按序匹配结果。默认无 API key 即可运行最小示例；模型连接由用户在设置中自行配置。0.2.0 为源码发布，桌面应用需本地用 Node.js 构建。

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

- Rust 内核统一处理审批、回执与结果核验循环
- 支持终端 UI、浏览器工作台与 Electron 桌面端同一份本地历史
- 无 API key 的最小示例可验证决策-执行循环
- 后续提醒在重启后由本地服务补发检查结果

## 适用场景

- 让 agent 修改代码并审阅 diff 与测试结果
- 为文件检查设定延后复查提醒
- 本地优先方式管理个人任务与对话历史

## 场景标签

`Agent 框架` `AI 助手` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Jeeves is a local agent workbench built on a Rust engine.** Watch commands run, review the patch beside the conver
> L56: ## One kernel, three ways to check the outcome

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-21"]
    y-axis "stars" 45 --> 119
    line [51, 53, 59, 65, 102, 111, 112, 113, 112, 112]
```

2026-11-22 51 → 2026-12-21 112（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a93f1ed47508` · [字段定义](../../DATASET.md)*

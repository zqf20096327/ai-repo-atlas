# macd2/Crew

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/macd2/Crew) · [官网](https://crew.forgecoreai.com) · 个人维护

**Hermes Agent 的插件：一条消息变成看板上经证明验证的工作**

作为 Hermes Agent 的插件运行：用户发出一条 /crew 消息后，系统向用户提问澄清（最多五问，常为零），生成包含目标、产物、落地位置、完成条件、证明命令与 token 预算的卡片契约，交由协调者持有卡片直到证明命令退出码为 0，结果在同一会话中返回。提供浏览器仪表盘、Hermes Web UI 标签页与 Desktop 原生页面三种界面，支持 JSON 文件定义角色阵容（lineup），自带多个证明脚本防回归。依赖 Hermes（含 1.x），在 Windows 上有专门适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 卡片契约机制：目标/产物/完成条件/证明命令/token 预算
- 协调者持有卡片直至证明命令 exit 0，结果回传同一会话
- JSON lineup 定义专属团队角色，自带 security/design/pentest 示例
- 浏览器仪表盘、Web UI 标签与 Desktop 原生页面共用同一 UI 源码

## 适用场景

- 把一条需求消息拆成带验证的看板任务交给 agent 团队完成
- 为安全、设计、渗透测试等场景预置专属 agent 阵容
- 在 Hermes 中替换其自带看板，用带证明的工作流管理卡片

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: Hermes plugin
> L20: **The smart kanban replacement for Hermes Agent.** Hermes
> L29: **card contract** - goal, artifact, where it lands, *done when*, a **proof command**, a token budget - and

## 星数曲线

```mermaid
xychart-beta
    title "macd2/Crew 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 29
    line [25, 27, 28, 28]
```

2026-12-03 25 → 2027-01-01 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `cd1a644184d8` · [字段定义](../../DATASET.md)*

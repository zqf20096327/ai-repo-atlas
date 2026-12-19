# agentvivekkumar/dontbemichael

⭐ 1,550 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**给小微企业用的本地多 Agent 办公室桌面应用，基于 Claude Code 订阅**

Electron 桌面应用，在本机运行一支由 Claude Code Agent 组成的虚拟办公室：Michael 作为办公室经理接收用户指令并把任务路由给各角色成员（财务、客服、销售、营销等）。每个成员有独立文件夹、邮箱权限与持久记忆，后台整理合并记忆条目；邮件支持 Gmail/IMAP 等多邮箱接入，发信分直接发送、审批发送、仅草稿三档，并有循环失败熔断与重启机制。依赖用户已有的 Claude 订阅或 Anthropic API key，macOS/Windows/Linux 提供安装包，MIT 许可，状态为 early release。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个成员是独立 Claude Code Agent，各带角色描述、工作风格与记忆
- 多邮箱按角色分发，发信分 Can send / Send on approval / Draft only 三档权限
- 熔断与重启机制：循环失败成员被引导、暂停、停止，卡住的自动重启
- 按业务类型推荐 Office Pack 起始团队，雇用向导检查岗位重叠

## 适用场景

- 让 AI 团队分角色处理小企业的客服与销售邮箱
- 管理员审批或放行成员自动回复邮件
- 按小时计划自动整理支持收件箱并汇报待决策事项

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L37: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L39: Each team member is a Claude Code agent with a specific role
> L44: Everything runs on your computer, on the Claude plan you already have. Each team member has a

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 497 --> 1645
    line [594, 595, 596, 595, 594, 593, 592, 594, 593, 592, 793, 1245, 1395, 1441, 1469, 1498, 1512, 1529, 1544, 1550]
```

2026-11-20 594 → 2026-12-19 1,550（+956）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `952813cb44fe` · [字段定义](../../DATASET.md)*

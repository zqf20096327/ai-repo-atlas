# agentvivekkumar/dontbemichael

⭐ 1,512 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**小企业主的本地多 agent 办公室桌面应用，基于 Claude Code 订阅**

桌面应用（Electron），在本地运行为企业组建的一组 AI 团队成员：按业务类型（餐饮、零售、专业服务等）从 Office Pack 建议团队，每个成员是一个有明确职责、独立文件夹与记忆的 Claude Code agent，管理者 Michael 负责分发工作并只上报需要用户决策的事项。核心机制包括每角色专属邮箱（Gmail/IMAP，密码本地加密）、发送审批流程（可发送/需批准/仅草稿）、定时任务、循环失败的熔断与重启，以及可视化办公室界面。仅支持 macOS 与 Windows 11，需要已有的 Claude 订阅或 Anthropic API key；Outlook/Microsoft 365 暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按业务类型一键组建多角色 agent 团队，Michael 统一调度工作
- 每角色专属邮箱与分级发送权限（立即发送/需批准/仅草稿），可按类别一次性授权
- 每个成员有独立文件夹与可整理的持久记忆
- 循环失败熔断、卡住自动重启，需花钱/删改事项交用户审批

## 适用场景

- 让多个 AI 成员分别接管财务、客服、销售等邮箱并定时处理邮件
- 只与 Michael 对话，把任务分派给对应岗位并只在需要决策时被打扰
- 监控团队各成员的实时工作状态与定时报告

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L38: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L40: Each team member is a Claude Code agent with a specific role
> L45: Everything runs on your computer, on the Claude plan you already have. Each team member has a

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 18 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 499 --> 1604
    line [591, 594, 595, 596, 595, 594, 593, 592, 594, 593, 592, 793, 1245, 1395, 1441, 1469, 1498, 1512]
```

2026-11-17 591 → 2026-12-16 1,512（+921）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `e8bd7c96ae8a` · [字段定义](../../DATASET.md)*

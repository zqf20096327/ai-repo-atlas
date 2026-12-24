# agentvivekkumar/dontbemichael

⭐ 1,579 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**基于已有 Claude Code 订阅的本地多 Agent 办公室桌面应用**

面向小企业的本地桌面应用（Electron），在用户已有的 Claude 订阅上运行多个 Claude Code Agent，按部门组织成办公室。每个成员有角色描述、工作风格、独立文件夹与记忆，经理 Agent Michael 负责任务路由与待决事项上报。支持为每个角色绑定独立邮箱（IMAP/Gmail 等），按 Can send/Send on approval/Draft only 控制发信权限，附件不执行、密码本地加密。提供角色雇佣向导、定时任务、可视化办公场景。macOS/Windows/Linux 安装包分发，MIT 许可，状态为早期版本；Outlook/Microsoft 365 暂不支持。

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

- 每个团队成员为带独立文件夹与持久记忆的 Claude Code Agent，后台整理合并记忆
- 每角色绑定独立邮箱，支持 Can send/Send on approval/Draft only 三级发信权限与同类邮件一次性批准
- 经理 Agent 独占任务分发，卡住的 Agent 由应用重启而非转交用户
- 雇佣向导四步建角色，自动检查角色间职责重叠

## 适用场景

- 让多个 AI 成员分部门处理客服、销售、财务邮件
- 需要审批后才发出对外邮件的自动化流程
- 按业务类型快速配置一组岗位并定时巡检收件箱

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L37: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L39: Each team member is a Claude Code agent with a specific role
> L44: Everything runs on your computer, on the Claude plan you already have. Each team member has a

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 494 --> 1677
    line [595, 594, 593, 592, 594, 593, 592, 793, 1245, 1395, 1441, 1469, 1498, 1512, 1529, 1544, 1550, 1559, 1562, 1570, 1573, 1579]
```

2026-11-25 595 → 2026-12-24 1,579（+984）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `535ff928dedc` · [字段定义](../../DATASET.md)*

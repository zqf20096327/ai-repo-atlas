# agentvivekkumar/dontbemichael

⭐ 1,570 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**为小企业运行一支 AI 代理办公室的桌面应用**

基于 Claude Code 的桌面应用（Electron），为本地产出多代理协作：按业务类型推荐团队，每个成员是带独立文件夹与记忆的代理，Michael 作为主管路由任务。支持接入 Gmail/IMAP 多邮箱、按成员分配收发权限（直接发送/审批后发送/仅草稿）、定时任务、后台整理的长期记忆、熔断与审批机制。本机运行，复用已有 Claude 订阅，也可用 Anthropic API key。MIT 许可，状态为 early release。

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

- 每个业务角色是独立 Claude Code 代理，拥有自己的文件夹与记忆
- 多邮箱接入（Gmail/IMAP 等），按成员控制读取与发送权限
- Michael 主管统一路由任务并每小时运行 standup
- 审批流、熔断与记忆整理等治理机制

## 适用场景

- 让多个 AI 代理分工处理企业邮件与日常事务
- 给客服/销售邮箱配置自动应答与审批流程
- 用现有 Claude 订阅在本机运行多代理办公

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
    x-axis ["2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 495 --> 1667
    line [595, 594, 593, 592, 594, 593, 592, 793, 1245, 1395, 1441, 1469, 1498, 1512, 1529, 1544, 1550, 1559, 1562, 1570]
```

2026-11-23 595 → 2026-12-22 1,570（+975）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `bb7550f404e0` · [字段定义](../../DATASET.md)*

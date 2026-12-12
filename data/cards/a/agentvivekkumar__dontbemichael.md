# agentvivekkumar/dontbemichael

⭐ 1,395 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/agentvivekkumar/dontbemichael) · [官网](https://dontbemichael.com) · 个人维护

**小企业主的多 Agent 办公室：每个成员是分工的 Claude Code 代理**

基于 Electron 的 macOS/Windows 桌面应用，为小企业运行一组本地 AI 团队成员：每个成员是带角色描述、独立文件夹与记忆的 Claude Code 代理（财务、客服、销售、市场等），Michael 作为办公室经理路由任务、每小时开站会，只把需要决策的事项提交给用户。支持按业务类型推荐起步团队、为每个成员分配独立邮箱（IMAP/Gmail 等）并设发送审批策略、定时任务、1:1 对话、熔断与重启机制。依赖用户已有的 Claude 订阅或 Anthropic API key，状态为 early release。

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

- 每个团队成员是带独立文件夹与记忆的 Claude Code 代理
- 按业务类型提供 Office Pack 推荐团队，雇佣向导可检测岗位重叠
- 多邮箱分配与分级发送权限：直接发送/审批后发送/仅草稿
- 记忆后台整理合并，循环失败代理被引导、暂停或由应用重启

## 适用场景

- 让多个代理分管小企业的客服、销售、财务邮箱
- 代理定时整理收件箱并回复，重要邮件经我审批后发出
- 通过 Michael 集中派活，只在需要决策时被打断

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L37: Don't Be Michael is a desktop app that runs a small office of AI team members for your business.
> L39: Each team member is a Claude Code agent with a specific role
> L44: Everything runs on your computer, on the Claude plan you already have. Each team member has a

## 星数曲线

```mermaid
xychart-beta
    title "agentvivekkumar/dontbemichael 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 511 --> 1475
    line [591, 594, 595, 596, 595, 594, 593, 592, 594, 593, 592, 793, 1245, 1395]
```

2026-11-13 591 → 2026-12-12 1,395（+804）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `7905fc5a3a84` · [字段定义](../../DATASET.md)*

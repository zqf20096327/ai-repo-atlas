# microsoft/TwinX

⭐ 13 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/microsoft/TwinX) · [官网](https://microsoft.github.io/TwinX/) · 组织维护 · 中文 README

**在 Microsoft Teams 中让员工与个人 AI twin 协作的企业自托管平台**

基于 GitHub Copilot SDK/CLI 的企业级系统：每位员工在自己工作站上运行 AI twin（twin-main），经组织 Entra 租户内的 relay（twin-relay）桥接 Teams Bot Framework 消息，可加入 1:1、群聊与频道回答问题、起草交付物、执行定时任务；支持可选的 A2A twin 间协作（twin-peer-service），机器人间交换需先发布到 Teams。采用单租户自托管架构，本地 SQLite 存历史、OS 命令沙箱（MXC/Seatbelt/bwrap），非 owner 默认 allowlist 准入。管理员需一次性部署 Azure 资源，用户需 Copilot 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每位员工在工作站本地运行 AI twin，保留自有上下文、技能与许可工具
- Twin 间 A2A 协作，机器人间交换先经 Teams 保证人在环
- SKILL.md 工作流复用、可选 MCP 服务器、OS 命令沙箱（MXC/Seatbelt/bwrap）
- 单租户自托管，零客户端密钥，不向 Microsoft 发送遥测

## 适用场景

- 在 Teams 频道中让 twin 回答基于共享上下文的团队提问
- 私聊中让 twin 协助起草日程与演示计划
- 让不同成员的 twin 通过 A2A 直接协调任务

## 场景标签

`AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: **TwinX** brings AI twins into **Microsoft Teams**, powered by the **GitHub Copilot SDK and CLI**. Every teammate r
> L27: - **Local Copilot runtime & extensibility:** Run GitHub Copilot CLI/SDK sessions on your workstation with reusable 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/TwinX 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 13
    line [4, 6, 8, 9, 11, 12, 12]
```

2026-12-21 4 → 2027-01-02 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `13fc6704a6b0` · [字段定义](../../DATASET.md)*

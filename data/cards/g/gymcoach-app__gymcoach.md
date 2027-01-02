# gymcoach-app/gymcoach

⭐ 220 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/gymcoach-app/gymcoach) · [官网](https://demo-gymcoach.mesureprivee.com) · 个人维护

**自托管健身训练追踪应用，带基于个人训练数据的 AI 教练**

自托管的体能训练记录应用：力量训练组数/次数/RIR 记录、休息计时器、渐进负荷建议、超组组间、动作替换，进度侧提供 e1RM、肌群周容量与 MEV/MRV 热力图、个人记录板与训练日历；有氧部分支持从手表文件（FIT/TCX/GPX）导入。AI 部分包括自然语言训练录入解析、AI 周教练点评、从一句话生成训练计划，以及 ChatGPT/MCP 连接器，由用户自备 API key（Anthropic、OpenRouter 或本地模型）；不配置 key 时仍是完整追踪器。通过 Docker 单命令部署，MIT 许可，含离线 PWA 与多语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 教练读取用户训练数据，由用户自备 LLM key（Anthropic/OpenRouter/本地模型）
- 自然语言训练录入解析与一句话生成训练计划
- 离线优先 PWA 记录，多用户数据隔离
- 自带自主开发实验：Claude Code agent 维护仓库的开发循环

## 适用场景

- 在家用服务器上自托管健身追踪，数据不交给云服务
- 让 AI 教练基于我的真实训练数据给出周度点评与训练计划
- 无网络环境下离线记录训练组数并稍后同步
- 从手表 FIT/TCX/GPX 文件导入有氧训练记录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The self-hosted workout tracker with an AI coach that actually knows your training.**
> L49: With no AI key set, GymCoach is still a clean, fast tracker. Add a key later to

## 星数曲线

```mermaid
xychart-beta
    title "gymcoach-app/gymcoach 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 201 --> 220
    line [202, 203, 202, 207, 208, 209, 211, 212, 213, 215, 216, 217, 218, 219, 219]
```

2026-12-04 202 → 2027-01-02 219（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `69a68ab56ded` · [字段定义](../../DATASET.md)*

# gymcoach-app/gymcoach

⭐ 202 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/gymcoach-app/gymcoach) · [官网](https://demo-gymcoach.mesureprivee.com) · 组织维护

**自托管健身训练追踪应用，带基于个人训练数据的 AI 教练**

自托管的健身训练追踪器：提供组/次数/RIR 快速记录、休息计时器、超组、双进度建议、估计 1RM 与容量趋势、肌肉热力图、有氧与手表文件导入（FIT/TCX/GPX）、离线 PWA 等。AI 教练功能基于用户自身训练数据提供每周指导、对话与训练计划生成，支持配置 Anthropic、OpenRouter 或本地模型；未设置 AI key 时仍可作为纯追踪器使用。通过 Docker 一键自托管，MIT 许可，多用户数据隔离，另附 ChatGPT/MCP 连接器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 教练基于用户自己的训练数据运行，使用用户自选的 LLM key（Anthropic/OpenRouter/本地模型）
- 自然语言训练记录解析与 AI 训练计划生成
- 自托管对比表：本地数据库、5/3/1 等既有计划、手表有氧文件导入、无付费墙导出
- 该仓库本身由 Claude Code agent 自主开发流程维护（独立于应用内 AI 教练）

## 适用场景

- 在家庭服务器上自托管替代云端健身订阅应用
- 让 AI 教练基于自己的训练记录给出每周指导与计划
- 离线记录健身房训练，回家后同步
- 导入手表的有氧数据而不上传云端

## 场景标签

 · 领域:健身/健康

## 证据(README 行号)

> L49: With no AI key set, GymCoach is still a clean, fast tracker. Add a key later to
> L42: |AI coach that reads your sessions and explains why|✅|💰 subscription|❌|

## 星数曲线

```mermaid
xychart-beta
    title "gymcoach-app/gymcoach 星数(近 18 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 120 --> 210
    line [127, 182, 183, 184, 185, 187, 190, 196, 198, 199, 200, 202, 200, 201, 202, 203, 202, 202]
```

2026-11-07 127 → 2026-12-07 202（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4c31b9c2a2cb` · [字段定义](../../DATASET.md)*

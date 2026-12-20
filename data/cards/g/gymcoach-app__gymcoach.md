# gymcoach-app/gymcoach

⭐ 213 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/gymcoach-app/gymcoach) · [官网](https://demo-gymcoach.mesureprivee.com) · 组织维护

**自托管健身训练追踪应用，接入 LLM 教练**

自托管的健身训练追踪器，覆盖力量与有氧记录：组/次数/RIR 快速记录、e1RM 与容量分析、肌肉热图、手表 FIT/TCX/GPX 文件导入、离线 PWA、多用户数据隔离与 11 种界面语言。未配置 AI key 时仍是完整追踪器；配置 ANTHROPIC_API_KEY、OpenRouter 或本地模型后启用 AI 教练、对话与训练计划生成。通过 Docker 一条命令部署，MIT 许可，仓库由 Claude Code agent 参与维护。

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

- 离线优先 PWA，支持自然语言录入训练组（AI 解析）
- 接入 Claude/OpenRouter/本地模型，自带 key 运行 AI 教练
- 无 AI key 时仍为完整可用的训练追踪器
- 支持 ChatGPT/MCP 连接器与手表 cardio 文件导入

## 适用场景

- 在家用服务器上自托管替代云端健身订阅应用
- 用 AI 教练基于自己的训练数据生成计划并解释建议
- 无网络环境下离线记录健身房训练
- 从手表文件导入有氧数据并查看力量进度图表

## 场景标签

 · 领域:健康健身/自托管应用

## 证据(README 行号)

> L49: With no AI key set, GymCoach is still a clean, fast tracker. Add a key later to
> L54: All you need is Docker on an x86_64 host (arm64 images are tracked in #411).

## 星数曲线

```mermaid
xychart-beta
    title "gymcoach-app/gymcoach 星数(近 16 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 197 --> 214
    line [198, 199, 200, 202, 200, 201, 202, 203, 202, 207, 208, 209, 211, 212, 213, 213]
```

2026-11-21 198 → 2026-12-20 213（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3682624c6f36` · [字段定义](../../DATASET.md)*

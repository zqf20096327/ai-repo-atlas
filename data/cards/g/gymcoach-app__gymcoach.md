# gymcoach-app/gymcoach

⭐ 208 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/gymcoach-app/gymcoach) · [官网](https://demo-gymcoach.mesureprivee.com) · 个人维护

**自托管健身训练追踪器，内置基于个人训练数据的 AI 教练**

可自部署的力量与有氧训练追踪应用：记录组数/次数/RIR、内置休息计时器、杠铃配重计算、渐进负荷建议、超.set 组管理、1RM/容量趋势与肌肉热力图，支持从手表文件导入有氧数据（FIT/TCX/GPX）、离线 PWA 与多用户数据隔离。AI 部分包括自然语言训练记录解析、AI 教练周报对话与一句话生成训练计划，运行在用户自选的 LLM key 上；不配置 key 时仍可作为纯追踪器使用。通过 Docker 一条命令部署，数据存自建 Postgres，MIT 许可。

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

- AI 教练、对话与程序生成，支持 Anthropic/OpenRouter/本地模型 key
- 自然语言快速录入训练组（由 AI 解析）
- e1RM/容量/肌肉热力图等进度分析，含停滞性检测与减载建议
- 离线 PWA 记录、FIT/TCX/GPX 有氧导入、多用户隔离

## 适用场景

- 在自己的服务器上记录力量与有氧训练并查看进度
- 让 AI 教练基于自己的历史数据给周度指导与训练计划
- 在健身房无网环境下离线记录训练
- 替代按订阅收费的云健身应用并保留数据自主权

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **The self-hosted workout tracker with an AI coach that actually knows your training.**
> L49: With no AI key set, GymCoach is still a clean, fast tracker. Add a key later to

## 星数曲线

```mermaid
xychart-beta
    title "gymcoach-app/gymcoach 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 182 --> 210
    line [184, 185, 187, 190, 196, 198, 199, 200, 202, 200, 201, 202, 203, 202, 207, 208, 208]
```

2026-11-12 184 → 2026-12-11 208（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `917f1e60e5bb` · [字段定义](../../DATASET.md)*

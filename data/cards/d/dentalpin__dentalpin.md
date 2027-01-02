# dentalpin/dentalpin

⭐ 181 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/dentalpin/dentalpin) · [官网](https://www.dentalpin.com) · 组织维护

**面向牙科诊所的自托管管理软件，内置可对话执行任务的 AI Copilot**

BSL 1.1（四年后转 Apache 2.0）的牙科诊所管理系统，覆盖患者档案、牙位图、预约排班、预算/发票/收款、RBAC 与报告。内置 agentic AI 助手：调用与 UI 相同的操作接口规划并执行多步任务，写操作需用户确认，每次工具调用按用户 RBAC 权限复核，PHI 在发送给 LLM 前做脱敏令牌化，LLM provider/模型/每诊所 token 预算可配置。提供 Docker 预构建镜像部署与源码开发方式，界面支持 13 种语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agentic 助手执行真实工具链：搜患者、改约、收款、汇总报表
- 工具调用按用户 RBAC 权限复核，写操作需中途确认
- PHI 脱敏令牌化后才离开本机，免费文本临床工具不走上云路径
- 模块化插件架构，每个模块向共享注册表发布 Copilot 工具

## 适用场景

- 牙科诊所管理患者档案、预约排班与账务
- 用自然语言让助手完成当日简报、催召回、补空档等流程
- 自托管并按诊所配置 LLM provider 与 token 预算

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: **Source-available (BSL 1.1) dental clinic management software, converting to Apache 2.0 four years after publicati
> L55: DentalPin ships with a built-in **agentic AI assistant** that turns the whole clinic into something you can simply 
> L59: This isn't a chatbot bolted on top. The Copilot is a true agent that **plans and executes multi-step tasks** by cal

## 星数曲线

```mermaid
xychart-beta
    title "dentalpin/dentalpin 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 135 --> 185
    line [139, 140, 144, 145, 149, 152, 154, 156, 157, 161, 162, 165, 169, 171, 173, 174, 175, 179, 181, 181]
```

2026-12-03 139 → 2027-01-02 181（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `160595b4a51c` · [字段定义](../../DATASET.md)*

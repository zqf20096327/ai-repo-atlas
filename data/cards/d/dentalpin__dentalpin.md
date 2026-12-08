# dentalpin/dentalpin

⭐ 149 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/dentalpin/dentalpin) · [官网](https://www.dentalpin.com) · 组织维护

**面向牙科诊所的自托管管理系统，内置对话式 AI Copilot**

Source-available（BSL 1.1，发布四年后转 Apache 2.0）的牙科诊所管理软件，覆盖患者档案、牙位图（odontogram）、预约排班、治疗方案目录、预算/发票/收款及五角色 RBAC。内置 agentic AI 助手：调用与 UI 相同的后端工具执行多步任务（检索患者、改约、记录收款），写操作需用户确认，PHI 在发往 LLM 前做 token 化脱敏且默认开启；LLM 提供方可按部署配置。通过 Docker Compose 预构建镜像部署，支持 12 种界面语言。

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

- agentic 助手执行多步任务，工具调用经 RBAC 执行点复核
- PHI 脱敏默认开启，自由文本临床工具不进入云路径
- 模块化插件架构，各模块向共享注册表发布 Copilot 工具
- Docker 预构建镜像一键部署，Caddy 自动 TLS

## 适用场景

- 诊所用一套自托管系统管理患者、排班与账单
- 用自然语言让 AI 助手完成改约、催款等日常操作
- 需要多语言界面和 API 优先架构的诊所平台化扩展

## 场景标签

 · 领域:医疗健康/诊所管理

## 证据(README 行号)

> L15: **Source-available (BSL 1.1) dental clinic management software, converting to Apache 2.0 four years after publicati
> L59: This isn't a chatbot bolted on top. The Copilot is a true agent that **plans and executes multi-step tasks** by cal
> L178: - **Role-based Access Control** — Five roles (admin, dentist, hygienist, assistant, receptionist) with granular pe

## 星数曲线

```mermaid
xychart-beta
    title "dentalpin/dentalpin 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 112 --> 148
    line [115, 118, 121, 122, 123, 125, 126, 128, 129, 131, 132, 133, 135, 137, 139, 140, 144, 145, 145]
```

2026-11-08 115 → 2026-12-08 145（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `813a02163a7c` · [字段定义](../../DATASET.md)*

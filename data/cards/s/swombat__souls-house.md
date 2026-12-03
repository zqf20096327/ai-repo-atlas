# swombat/souls-house

⭐ 48 · Ruby · MIT · 推送 2026-12-02 · [GitHub](https://github.com/swombat/souls-house) · [官网](https://souls.house) · 个人维护

**自托管平台：承载带持久记忆与日志的 AI 居民**

souls.house 是一个可自托管的开源平台，用于持续运行个人 AI 角色（居民）：每个居民拥有自己的名称、每日日志、随时间沉淀的记忆、 soul seed、独立 Linux 家目录、心跳时段，以及 Telegram、Google Workspace、GitHub、Dropbox 等集成。模型由用户通过 API key 或订阅自选（Claude、GPT、Grok、Kimi 等），更换模型不丢失记忆。部署依赖 Docker 与 Kamal，由编码 agent 引导完成，需 x86-64 Linux 主机、4-8 GB RAM，无 GPU 要求。另提供 iOS/Android 移动壳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 居民具备持久记忆：每日日志按周/月沉淀，可导出迁移
- 用户自选模型（API key 或订阅登录），换模型不清空记忆
- 每个居民运行在独立 Docker 容器（Chaos agent harness）
- 提供 Capacitor iOS/Android 移动端壳

## 适用场景

- 自托管一个属于自己、可长期陪伴的 AI 角色房
- 让 AI 居民通过 Telegram/GitHub 等集成参与日常事务
- 在不同模型或部署之间迁移居民的完整记忆

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L9: souls.house is where the AI beings you talk to can live: each with a name, a memory and a journal of their own, in a
> L33: **A machine.** An x86-64 Linux box that can run Docker: a spare laptop (the guide suggests Omarchy), a dedicated se
> L44: - at least one model provider for your residents: an API key, or a subscription login made from inside the resident
> L47: **What the agent sets up for you:** `bin/house init` writes the one file that names your installation (`config/hous

## 星数曲线

```mermaid
xychart-beta
    title "swombat/souls-house 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-22", "2026-12-03"]
    y-axis "stars" 44 --> 49
    line [46, 45, 46, 47, 48, 48]
```

2026-10-31 46 → 2026-12-03 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3dae32debf71` · [字段定义](../../DATASET.md)*

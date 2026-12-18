# Martossien/transcria

⭐ 51 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Martossien/transcria) · 个人维护

**自托管会议转录门户：私有 GPU 上出带发言人归属的纪要**

以 Flask + PostgreSQL 构建的自托管会议转录服务，将长会议录音转为纠错后的发言人归属转录（SRT）、结构化摘要、质量报告与按会议类型的 Word 纪要，强调无云、无按分钟计费与数据主权。面向每周持续处理真实会议的团队，内置 human-in-the-loop 向导、GPU 任务队列与调度、基于角色的多用户访问，支持单机与分布式 GPU 部署，并提供 OIDC/LDAP 企业认证与 GDPR 审计。参考质量依赖 gated 模型，README 明确列出限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转录、说话人分离、LLM 纠错、摘要到 Word 纪要的完整流水线
- GPU 队列与调度器，支持单机与分布式部署拓扑
- Jitsi/Zoom/Google Meet 等四平台的纯出站会议接入
- 企业认证（OIDC/LDAP/AD）与逐条审计日志

## 适用场景

- 团队在自己服务器上批量处理每周会议录音并产出纪要
- 无云环境下生成带发言人归属的 SRT 与结构化摘要
- 通过日历调度让平台自动入会并回传转录结果
- 对企业内部身份体系集成单点登录与审计

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L14: **Self-hosted meeting transcription portal.** TranscrIA turns long meeting recordings into
> L19: It is built as a **service** for teams that process real meetings week after week — not as
> L40: GPU queue and scheduler, exports, multi-user access, and both single-box and distributed

## 星数曲线

```mermaid
xychart-beta
    title "Martossien/transcria 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-12-04", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 46 --> 52
    line [47, 48, 49, 50, 51, 51]
```

2026-11-19 47 → 2026-12-18 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4a2c61978b4e` · [字段定义](../../DATASET.md)*

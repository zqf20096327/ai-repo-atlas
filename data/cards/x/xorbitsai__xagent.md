# xorbitsai/xagent

⭐ 310 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/xorbitsai/xagent) · [官网](https://docs.xagent.co) · 组织维护

**企业级 agent 平台：构建、部署并运营 AI teammates**

Xagent 是可自托管的 AI teammate 平台：teammate 是针对特定工作配置的可复用 agent，含指令、模型、技能、工具与知识库。用户在工作区直接运行任务，或在 Builder 中配置 teammate，通过分享链接、嵌入式 widget 或 REST API 发布给终端用户；支持定时运行、webhook、以及由 manager agent 调度的 Workforce。运营侧提供会话日志、执行步骤/工具调用追踪、监控与工具沙箱。模型可接入 API 提供商或经 Xinference 自托管。注意：源码可用许可证（source-available），TobyBot 为其上的商业平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Builder 中一站式配置 teammate 的模型、技能、工具、知识库
- 多种交付入口：分享链接、嵌入式 widget、REST API、定时/webhook
- Workforce 支持多个 teammate 由 manager agent 协调分派
- 会话日志与工具调用轨迹追踪，工具调用可启用沙箱

## 适用场景

- 搭建产品支持 teammate 回答客户安装、账户、计费问题
- 把内部流程配置为可复用 teammate 并定时运行
- 通过 REST API 把已发布的 teammate 接入自有应用

## 场景标签

`Agent 框架` `多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L21: Xagent is a self-hostable platform for **AI teammates**. A teammate is a reusable agent configured for a specific j
> L97: - **Models.** Connect supported API providers or serve your own models through Xinference.

## 星数曲线

```mermaid
xychart-beta
    title "xorbitsai/xagent 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-12-05"]
    y-axis "stars" 304 --> 311
    line [307, 305, 308, 309, 310, 310]
```

2026-11-02 307 → 2026-12-05 310（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ad5524059728` · [字段定义](../../DATASET.md)*

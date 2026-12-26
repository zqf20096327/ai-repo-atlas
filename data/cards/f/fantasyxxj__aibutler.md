# fantasyxxj/aibutler

⭐ 22 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/fantasyxxj/aibutler) · [官网](https://fantasyxxj.github.io/aibutler/site/) · 个人维护 · 中文 README

**让 AI 人格跨会话保有持久记忆与身份的桌面运行时**

一款 Electron 桌面应用，为长期运行的 AI agent 提供持久化运行环境：每个人格拥有独立的图存储记忆、身份与工具，可在会话结束、上下文压缩与进程重启后延续工作线程。核心是自研的嵌入式单文件图数据库引擎，以命题为单位存取记忆，召回融合词法匹配、本地嵌入与图上多跳扩散激活三种信号；记忆治理（先存后答、行动前查询、红线拦截）在工具调用层强制执行。支持多渠道接入（Telegram、飞书、钉钉、Discord 等）与事件驱动的 POST /v1/poke 唤醒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研嵌入式单文件图记忆引擎，命题级知识图谱与三信号混合召回
- 工具调用层强制记忆治理：先存后答、行动前查询、红线硬拦截
- 上下文压缩时自动写交接并延续身份，人格可导出为单文件迁移
- 多渠道常驻可达，支持 POST /v1/poke 事件驱动唤醒

## 适用场景

- 让跨项目长期协作的 AI 编程伙伴记住架构与历史教训
- 个人首席参谋：记住偏好与待办，通过 Telegram 远程跟进提醒
- 一个桌面运行多个人格（写手/分析师/审稿人）互相协作
- 让脚本、定时任务或监控告警唤醒 AI 人格自动处理事件

## 场景标签

`多智能体` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: > aibutler is a desktop runtime for long-running AI agents. Every persona has its own persistent memory, identity a
> L34: - **Model-agnostic**: a native agent engine that connects to official APIs, OpenAI-compatible endpoints or your own

## 星数曲线

```mermaid
xychart-beta
    title "fantasyxxj/aibutler 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 23
    line [10, 18, 20, 22, 22]
```

2026-12-05 10 → 2026-12-26 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `982181d9fd35` · [字段定义](../../DATASET.md)*

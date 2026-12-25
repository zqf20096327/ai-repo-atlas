# fantasyxxj/aibutler

⭐ 22 · HTML · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/fantasyxxj/aibutler) · [官网](https://fantasyxxj.github.io/aibutler/site/) · 个人维护 · 中文 README

**带持久图记忆与持久身份的桌面 AI agent 运行时**

面向个人开发者的桌面端长期运行 agent 运行时：每个 persona 拥有独立的持久记忆、身份与工具，跨会话、上下文压缩与重启保持线程连续。核心是内嵌单文件图记忆引擎，以命题为记忆单元，召回融合词法、端侧嵌入与图上多跳扩散激活三路信号；记忆治理在工具调用层强制执行（先存后答、行动前查记忆、红线硬过滤）。支持本地 API 事件驱动唤醒、Telegram/LINE 等多通道，以及 agent 自行编写并沙箱运行的插件。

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

- 内嵌单文件图记忆引擎：命题级知识图谱 + 三路信号混合召回
- 工具调用层强制的记忆治理：先存后答、行动前查询、红线硬拦截
- 持久身份：上下文压缩后写交接记录，persona 可导出单文件迁移
- agent 现场编写插件并沙箱热安装；事件驱动 POST /v1/poke 唤醒

## 适用场景

- 让 AI 助手记住我的偏好、承诺与未完事项并跨会话跟进
- 把编码伙伴的架构决策和历史 bug 根因沉淀为可检索记忆
- 多个 persona（写手/分析师/审稿人）同机协作并互相咨询
- 脚本、定时任务或监控告警通过本地 API 唤醒 persona 处理事件

## 场景标签

`AI 助手` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: > aibutler is a desktop runtime for long-running AI agents. Every persona has its own persistent memory, identity a
> L29: - **Purpose-built graph memory engine**: embedded, single-file, entirely on your machine. The unit of memory is a p
> L33: - **Model-agnostic**: a native agent engine that connects to official APIs, OpenAI-compatible endpoints or your own

## 星数曲线

```mermaid
xychart-beta
    title "fantasyxxj/aibutler 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 23
    line [10, 18, 20, 22]
```

2026-12-05 10 → 2026-12-25 22（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `34c59a3cc904` · [字段定义](../../DATASET.md)*

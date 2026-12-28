# fantasyxxj/aibutler

⭐ 23 · HTML · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/fantasyxxj/aibutler) · [官网](https://fantasyxxj.github.io/aibutler/site/) · 个人维护 · 中文 README

**给长期运行的 AI 人格提供持久记忆与身份的桌面运行时**

基于 Electron 的桌面应用，让每个 AI 人格拥有独立、持久的记忆、身份与工具：内置自研嵌入式单文件图记忆引擎，以命题为存储单元，召回融合词法匹配、本地嵌入与图上多跳扩散激活三类信号；记忆治理（先存后答、行动前查询、红线硬拦截）在工具调用层强制执行。人格支持上下文压缩后的接续、多人格互询、导出为单文件迁移，并可经 Telegram、飞书、钉钉、Discord 等渠道触达。面向需要在多个项目中长期使用 AI 协作者的普通用户与开发者。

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

- 自研嵌入式图记忆引擎：命题级知识图谱，三信号混合召回
- 工具调用层强制记忆治理：先存后答、红线硬过滤、纠正即改写规则
- 人格持久身份：自动压缩并写交接，导出单文件即可整机迁移
- 事件驱动接入：外部系统经 POST /v1/poke 唤醒指定人格处理

## 适用场景

- 让 AI 助手记住我的偏好、承诺与未完事项并跨会话跟进
- 给编码助手积累项目架构与历史 bug 根因的记忆
- 同时维护写作、分析、审校等多个人格并让它们互相协作
- 脚本或监控告警触发时自动唤醒人格处理事件

## 场景标签

`AI 助手` `多智能体` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: > aibutler is a desktop runtime for long-running AI agents. Every persona has its own persistent memory, identity a
> L29: - **Purpose-built graph memory engine**: embedded, single-file, entirely on your machine. The unit of memory is a p

## 星数曲线

```mermaid
xychart-beta
    title "fantasyxxj/aibutler 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 9 --> 24
    line [10, 18, 20, 22, 23, 23]
```

2026-12-05 10 → 2026-12-28 23（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fc43e3897ae2` · [字段定义](../../DATASET.md)*

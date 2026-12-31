# yearring/yearring

⭐ 3 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yearring/yearring) · [官网](https://yearring.github.io/yearring/) · 个人维护 · 中文 README

**给 AI 伴侣装上不依赖上下文的长期记忆插件**

为 DeepSeek Harness（DSH）设计的本地优先记忆系统：对话原话只追加存入 events.jsonl，派生出 who/time/topic/mood/action 五维书签与倒排索引，旧记忆按幂律衰减沉入冷盘而非删除；召回采用字面优先、向量兜底的双路策略，元讨论自动降权；并在对话进行中主动把相关旧事注入 AI 上下文。数据全部留在本地，仓库为空库。Windows + DSH 环境，Node 22.15+ 运行，Python 3.10+ 为可选向量依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原话只追加不删除的真相源存储，索引与向量均为派生投影
- 字面优先 + 向量兜底双路召回，元讨论降权 ×0.15
- 主动浮现：后台自动检索并在合适时机注入上下文
- 提供只读状态页、计划任务自动同步与健康体检脚本

## 适用场景

- 让 AI 伴侣在新会话中记得之前聊过的事
- 长期陪伴场景下记录心愿、待看清单与踩过的坑
- 希望记忆数据完全留在本地不传云端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: > **给 AI 伴侣的长期记忆插件。**
> L14: **给 DeepSeek Harness（DSH）用的本地优先 AI 记忆系统。**
> L46: - **浮现层**：年轮在后台自动检索，把想起的旧话拍进 AI 的上下文 `<yearring-surface>` —— 不是等你问，而是它自己想起来。

## 星数曲线

```mermaid
xychart-beta
    title "yearring/yearring 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `50c488375ee9` · [字段定义](../../DATASET.md)*

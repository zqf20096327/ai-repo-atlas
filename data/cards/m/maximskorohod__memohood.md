# maximskorohod/memohood

⭐ 27 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/maximskorohod/memohood) · 个人维护

**hermes-agent 的对话记忆插件：跨会话自动回忆事实**

作为 hermes-agent 的 memory.provider 插件运行：每轮对话前自动检索相关事实并注入提示，对话后在后台抽取事实。检索采用 FTS5/BM25 全文与向量搜索（默认 Cloudflare BGE-M3，可切本地 fastembed）经 RRF 合并，可选 Cohere 重排；事实抽取默认走免费关键词信号，争议案例调用 Gemini flash-lite；冲突事实以 SUPERSEDE 机制版本化，置信度按遗忘曲线夜间衰减，pinned 条目不衰减，外部调用计入带月度上限的花费台账。本地 SQLite 存储，跨模型可用。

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

- 混合检索：FTS5/BM25+向量搜索经 RRF 合并，可选 Cohere 重排
- SUPERSEDE 版本化：新事实替换旧事实，旧记录进带日期历史
- Model2Vec 离线门控与夜间置信度衰减（Ebbinghaus 曲线），pinned 条目不衰减
- Python 3.11+，本地 SQLite 存储，一条命令安装

## 适用场景

- 让 hermes-agent 在新会话中记住用户的事实、决定与偏好
- 避免重复向 agent 手动提供背景信息
- 管理相互矛盾的事实更新并保留历史

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: MemoHood — это плагин памяти диалогов для hermes-agent. Представьте, что у агента появился личный дневник: он сам з
> L27: Без памяти агент помнит только то, что помещается в текущий контекст: начали новую сессию — и всё, что было вчера, 

## 星数曲线

```mermaid
xychart-beta
    title "maximskorohod/memohood 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `da98b12a27f9` · [字段定义](../../DATASET.md)*

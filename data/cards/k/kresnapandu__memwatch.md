# kresnapandu/memwatch

⭐ 14 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kresnapandu/memwatch) · 个人维护

**为 LLM agent 记忆做时效检测与自动过期的 Python 库**

面向 LLM agent 记忆系统的工具库：为每条存储的事实计算随时间衰减的新鲜度分数（基于艾宾浩斯遗忘曲线），在新输入到来时检测与旧记忆的矛盾并给出置信度，按类别（雇佣/位置/联系方式等 9 类）配置不同半衰期的 TTL，分数跌破阈值时标记 STALE 并最终自动过期。提供 pip 包、CLI 命令与 report 报表；可选 sentence-transformers 嵌入，也可切换纯标准库零依赖模式；另附 mem0、LangChain、自定义 SQLite 三种集成适配器。基准测试部分标注为即将提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Ebbinghaus 遗忘曲线衰减 + 访问频率加成的新鲜度评分
- 9 类事实类别各自的 TTL 半衰期配置，可按部署自定义
- 矛盾检测：新信息与旧记忆冲突时打置信度分数
- 提供 mem0/LangChain/SQLite 集成适配器与 CLI

## 适用场景

- 让长期记忆的 agent 不再使用过时的用户信息
- 为 agent 记忆库做定期时效巡检与告警
- 在不改表结构的前提下为既有 SQLite 记忆库接入过期机制

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: **Agent memory goes stale. memwatch detects when — and expires it automatically.**
> L16: memwatch solves this with three complementary mechanisms. First, temporal decay: every stored fact accumulates a fr

## 星数曲线

```mermaid
xychart-beta
    title "kresnapandu/memwatch 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-23 14 → 2026-12-26 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f3cbf38d8cd5` · [字段定义](../../DATASET.md)*

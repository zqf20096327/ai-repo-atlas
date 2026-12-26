# canglight/dsh-chain

⭐ 24 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/canglight/dsh-chain) · 个人维护 · 中文 README

**给 DSH 用的思维链记忆插件：记住决策依据并按遗忘曲线分级衰减**

面向 DeepSeek Harness（DSH）的记忆插件，把每条记忆存为「判断+依据+犹豫+结论」，按 8 个池的半衰期分级衰减。每轮按字符预算将记忆渲染进系统提示，检索走 jieba 分词 IDF 与字符二元组两路 RRF 融合，提供 chain_append/recall/about 等 8 个工具、每日 18:00 后自动「夜巡」整理报告，以及 3D 星云可视化 tab。数据存本地 JSONL，不发遥测；仅作者本机 Windows + DSH 0.2.0-rc 验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个记忆池按半衰期分级遗忘，被想起次数拉长半衰期
- 每轮按字符预算从磁盘重渲染注入，上下文压缩后仍在
- IDF + 字符二元组两路 RRF 融合检索，附 14 条查询评估脚本
- 夜巡报告含矛盾候选、同事件对账等 10 个检查小节

## 适用场景

- 让 AI 助手在多轮对话中保留之前决策的理由
- 长期陪伴场景下给记忆设置不同保留时长
- 对 agent 记忆做每日自动审查与归档整理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: > 给 DeepSeek Harness 用的记忆插件。
> L84: |`chain_append`|写一条判断（judgement / evidence / hesitation / conclusion / tags / weight，可选 eventId）|

## 星数曲线

```mermaid
xychart-beta
    title "canglight/dsh-chain 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 23, 24, 24]
```

2026-11-27 22 → 2026-12-26 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ebbefc740a40` · [字段定义](../../DATASET.md)*

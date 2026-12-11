# Zafer-Liu/book-learning

⭐ 46 · Python · GPL-3.0 · 推送 2026-11-01 · [GitHub](https://github.com/Zafer-Liu/book-learning) · 个人维护 · 中文 README

**自托管多账户教材学习助手：AI 回答逐句附原文引用**

Flask 单实例自托管应用，上传 Markdown/TXT/DOCX 教材后提供问答、章节讲解、要点大纲、自测四种学习模式。核心机制是 C/W 双轨引用校验：服务端在检索时分配引用标签，模型只能使用给定标签，缺失引用或编造标签的回答整体拒绝且不入库。检索走词汇、FTS5、向量三通道 RRF 融合，无嵌入服务时降级为关键词检索；长对话超阈值自动压缩。单 Gunicorn worker + SQLite，扩展前需外置数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C/W 双轨引用校验，无证据即明确拒答
- 三通道检索（词汇/FTS5/向量）等权 RRF 融合
- 9000 字符+6 消息阈值的服务端自动对话压缩
- 批注阅读器与 Anki 兼容 CSV 导出

## 适用场景

- 把自己的教材上传后做带原文引用的问答学习
- 按章节生成要点大纲和自测题并导出到 Anki
- 小范围多账户共享的自托管学习站点

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12: Book Learning (「书内」, a.k.a. BOOKNOTE) is a self-hostable, multi-account textbook study workspace: upload Markdown /
> L74: - **Evidence-constrained generation** — as in Diagram 4: answers must stand on this turn's retrieved evidence; othe

## 星数曲线

```mermaid
xychart-beta
    title "Zafer-Liu/book-learning 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-11-12 45 → 2026-12-11 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c9cc171b5da1` · [字段定义](../../DATASET.md)*

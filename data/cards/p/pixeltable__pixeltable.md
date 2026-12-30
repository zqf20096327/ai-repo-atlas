# pixeltable/pixeltable

⭐ 1,684 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/pixeltable/pixeltable) · [官网](https://www.pixeltable.com) · 组织维护

**AI 应用的数据库与编排系统：模型调用即数据列**

以 Python/TypeScript 类声明表结构、把模型推理与媒体变换声明为计算列的数据系统，插入行时自动执行推理与转换并存储结果，经 FastAPI 路由以 API 端点对外提供。内置多媒体列类型（视频/音频/图像/文档）、物化视图与嵌入索引（无需独立向量库）、CLI 管理表与服务。本地运行在自带 PostgreSQL 实例上，亦有同代码的云端托管版。要求 Python 3.11+，示例需 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算列机制：模型推理与媒体转换写入数据模式，插入即执行
- 物化视图与嵌入索引自动同步，无需独立向量数据库
- 预打包多家推理服务商集成与 Hugging Face 模型类
- Python 与 TypeScript 双 SDK，CLI 可建表并启停服务

## 适用场景

- 为文档问答、带工具与记忆的 agent 搭建 API 后端
- 构建可文本搜索的视频库（转录+帧索引）
- 为 PDF/图像集合建立句子与页面级相似度检索
- 管理版本化的 ML 训练集与模型/prompt 评测

## 场景标签

`模型评测` `文档问答` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L20: Pixeltable is a database and orchestration system for AI applications. Declare your tables as Python classes, and
> L166: You need Python 3.11 or later and the `ffmpeg` command-line tool, which Whisper uses to read audio. Whisper and CL
> L170: pip install -U 'pixeltable[serve]' openai-whisper transformers spacy

## 星数曲线

```mermaid
xychart-beta
    title "pixeltable/pixeltable 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1666 --> 1685
    line [1667, 1668, 1669, 1670, 1671, 1670, 1671, 1673, 1674, 1676, 1677, 1678, 1681, 1684]
```

2026-12-01 1,667 → 2026-12-30 1,684（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `80453478600d` · [字段定义](../../DATASET.md)*

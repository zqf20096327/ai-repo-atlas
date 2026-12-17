# NanoNets/nanoindex

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/NanoNets/nanoindex) · [官网](https://nanoindex.nanonets.com) · 组织维护

**面向长文档的 Agentic RAG 框架：像素级引用答案**

针对长结构化文档的检索问答工具：不采用切块+嵌入，而是用 Nanonets OCR-3 提取目录与章节层级构建树索引，可选构建实体关系图；LLM agent 多轮导航树并直接读取页面图像，答案附带页码与像素坐标引用。支持单文档查询（三种模式）与跨文档知识库（markdown wiki，可在 Obsidian 浏览）。索引与图谱可存为 JSON 复用。不适合短文档（<10 页）与亚秒级延迟需求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 树索引+实体图保留文档层级结构，替代切块嵌入
- 答案引用精确到页码与像素坐标
- 三种查询模式按 LLM 调用次数与精度权衡
- 跨文档知识库输出为带 [[backlinks]] 的 markdown wiki

## 适用场景

- 对 10-K 财报、合同等长文档做多跳问答
- 审计/合规场景要求答案附可核验的原文引用
- 跨多年份财报做汇总性问题

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **Open-source agentic harness for long documents.**
> L49: When you ask a question, an LLM agent navigates this tree across multiple rounds. It reads page images directly. It
> L58: export NANONETS_API_KEY=your_key    # free at docstrange.nanonets.com (10K pages)

## 星数曲线

```mermaid
xychart-beta
    title "NanoNets/nanoindex 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-17"]
    y-axis "stars" 71 --> 74
    line [72, 73, 73]
```

2026-11-18 72 → 2026-12-17 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b9183b26865f` · [字段定义](../../DATASET.md)*

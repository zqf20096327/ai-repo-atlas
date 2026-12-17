# molly554/whiteboard-ai-tutor

⭐ 621 · HTML · MIT · 推送 2026-12-16 · [GitHub](https://github.com/molly554/whiteboard-ai-tutor) · [官网](https://molly554.github.io/whiteboard-ai-tutor/) · 个人维护 · 中文 README

**开源白板 AI 家教协议与基准：边画边讲、可打断**

一个将 LLM 用作白板家教的开源协议及参考实现：模型流式输出 JSON 绘图指令，浏览器将其播放为手写笔画，学生打断时把当前板书回传给模型继续生成。仓库同时包含对 Claude、Gemini、DeepSeek 六个模型在八种场景、288 次生成、64 块盲评板书上的基准结果与排行榜。课程为录制回放，无实时语音；生成新课程需自备 API key。支持课程 PDF 导出与双语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型流式输出 JSON 绘图指令，浏览器播放为手写白板
- 学生打断时将板书对象（id/边界框/文本）回传给模型续写
- 六模型、288 次运行、64 块盲评板书的基准与排行榜
- 课程可保存为 A4 横版 PDF，本地浏览无需 API key

## 适用场景

- 用任意 LLM 生成逐笔讲解的白板课程并回放
- 对比不同模型在同一问题上的板书质量与成本
- 研究学生打断式教学的交互协议设计

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L29: An AI tutor (or AI teacher) that writes, draws and erases on a whiteboard while it talks — and lets the student cut
> L31: a browser plays them as handwriting, and when the student interrupts, the app sends the board back to the model.
> L35: - **A reference implementation** of that loop: the protocol, a whiteboard player, and a runner for Claude, Gemini a

## 星数曲线

```mermaid
xychart-beta
    title "molly554/whiteboard-ai-tutor 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 180 --> 661
    line [220, 256, 359, 453, 522, 548, 556, 567, 571, 576, 580, 581, 587, 588, 590, 592, 594, 593, 595, 601, 607, 610, 616, 621]
```

2026-11-18 220 → 2026-12-17 621（+401）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `60246a07d717` · [字段定义](../../DATASET.md)*

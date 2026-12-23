# molly554/whiteboard-ai-tutor

⭐ 650 · HTML · MIT · 推送 2026-12-18 · [GitHub](https://github.com/molly554/whiteboard-ai-tutor) · [官网](https://molly554.github.io/whiteboard-ai-tutor/) · 组织维护 · 中文 README

**开源白板 AI 教学协议与基准：边画边讲、可打断**

项目定义一个小协议：LLM 以 JSON 流式输出绘图指令，浏览器播放器逐步呈现为手写板书，学生打断时应用把当前板面回传给模型继续作答。仓库含该循环的参考实现（协议、播放器、Claude/Gemini/DeepSeek 三家 runner）和一个基准：同一冻结提示、8 个场景、6 个模型、288 次生成、64 块经盲审的板书，附带排行榜、模型对比页、课次 PDF 导出。录播课次可直接回放；生成新课次需自备 API key 运行 benchmark runner，不是托管教学应用。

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

- 模型仅输出 JSON 绘图指令，播放器渲染为手写板书（6 种操作，1600×900 画布）
- 学生可打断，应用将板面对象（id/类型/边界框/文本）回传模型续写
- 6 模型 × 8 场景 × 288 次运行的基准，64 块盲审板书可回放与对比
- 实验性 widget 操作（协议 v1.1 草案）支持学生拖拽图形作答

## 适用场景

- 回放并对比不同 LLM 在同一问题上的白板讲解
- 用 benchmark runner 和自己的 API key 生成新课次
- 把完整课次导出为 A4 横向 PDF 用于复习
- 复现或扩展该教学协议的评测方法

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L31: An AI tutor (or AI teacher) that writes, draws and erases on a whiteboard while it talks — and lets the student cut
> L32: in — looks like a model capability. It isn't. It is a small protocol: the model streams drawing instructions as JSO
> L37: - **A reference implementation** of that loop: the protocol, a whiteboard player, and a runner for Claude, Gemini a
> L39: - **A benchmark** of how well they teach: same prompt, same eight scenarios (science, maths, economics), six models

## 星数曲线

```mermaid
xychart-beta
    title "molly554/whiteboard-ai-tutor 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 538 --> 660
    line [548, 556, 567, 571, 576, 580, 581, 587, 588, 590, 592, 594, 593, 595, 601, 607, 610, 616, 621, 627, 634, 638, 640, 644, 650]
```

2026-11-24 548 → 2026-12-23 650（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2a39072f1b47` · [字段定义](../../DATASET.md)*

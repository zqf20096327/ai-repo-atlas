# molly554/whiteboard-ai-tutor

⭐ 667 · HTML · MIT · 推送 2026-12-27 · [GitHub](https://github.com/molly554/whiteboard-ai-tutor) · [官网](https://molly554.github.io/whiteboard-ai-tutor/) · 个人维护 · 中文 README

**AI 导师在交互白板上逐步画图讲解数学与科学**

以浏览器播放器为核心的教学项目：LLM 按「冻结协议」输出叙述行与 JSON 绘图指令（write/line/rect/ellipse/path/erase 六种操作），浏览器逐步动画呈现白板课程，支持学生打断后模型基于当前板面继续绘制。附带 288 次、6 模型（Claude/Gemini/DeepSeek 家族）的盲评基准、64 块板的人工评审排行榜与成本/延迟数据，以及可拖拽交互组件实验和 PDF 导出。示例使用录播课程，无需 API key；生成新课程需 OpenRouter key。桌面端需 Chrome/Edge。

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

- 开放绘图协议：LLM 输出叙述+JSON 绘图指令，浏览器逐笔动画
- 打断续讲：把当前板面对象发给模型，仅生成增量步骤
- 288 次运行、6 模型基准与盲评排行榜（含首笔延迟与单课成本）
- 本地答案检查与 PDF 导出，无 API key 或服务端 PDF 服务

## 适用场景

- 给学生学习数学、科学、经济学的逐步白板讲解
- 对比不同模型在同一问题上讲解与作图的表现
- 离线回放录播课程并导出每一步的讲义 PDF

## 场景标签

`模型评测` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L89: The open drawing protocol pairs a line of explanation with JSON drawing commands. The browser animates each step. A
> L163: The original LLM benchmark covers **288 runs** across **6 models** in the Claude, Gemini and DeepSeek families. We
> L19: - **AI tutor** · Why is the Northern Hemisphere warmer in July when Earth is farther from the Sun? Replay a student

## 星数曲线

```mermaid
xychart-beta
    title "molly554/whiteboard-ai-tutor 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 572 --> 675
    line [580, 581, 587, 588, 590, 592, 594, 593, 595, 601, 607, 610, 616, 621, 627, 634, 638, 640, 644, 650, 653, 656, 659, 663, 667]
```

2026-11-29 580 → 2026-12-28 667（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f6bc537bd527` · [字段定义](../../DATASET.md)*

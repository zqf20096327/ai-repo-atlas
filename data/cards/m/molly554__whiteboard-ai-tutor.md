# molly554/whiteboard-ai-tutor

⭐ 677 · HTML · MIT · 推送 2026-12-30 · [GitHub](https://github.com/molly554/whiteboard-ai-tutor) · [官网](https://molly554.github.io/whiteboard-ai-tutor/) · 个人维护 · 中文 README

**在交互白板上逐步绘图讲解数理的 AI 导师与模型评测**

该项目以浏览器播放器呈现 LLM 生成的白板课程：模型按冻结的绘图协议输出叙述文本加 JSON 绘图指令（write/line/rect/ellipse/path/erase 六种操作），前端逐步动画绘制，支持学生打断追问（发送当前画板对象 id 与坐标，模型续绘）。演示使用录制课程，无需 API key；自建课程需经 OpenRouter 调用模型。附带 288 次 run、6 个模型的基准评测（盲审 64 块画板）与排行榜、课程 PDF 导出、32 个脚本化输入的回归测试。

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

- 开放绘图协议：LLM 输出叙述与 JSON 绘图指令，浏览器流式动画
- 打断续绘：发送画板对象清单，模型仅生成新步骤并可按 id 修改
- 288 runs × 6 模型基准，64 块画板盲审与排行榜（首笔延迟、成本）
- 可拖拽交互组件实验（供需曲线、四季）与课程 PDF 导出

## 适用场景

- 回放数学/科学/经济学的白板动画课程
- 对比不同模型对同一问题的画板讲解质量
- 学生拖动曲线图检验预测并继续课程
- 以 PDF 打印每一步画板内容做讲义

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **An open-source AI tutor that teaches math and science by drawing each step on an interactive whiteboard.**
> L89: The open drawing protocol pairs a line of explanation with JSON drawing commands. The browser animates each step. A
> L95:   Q([Student question]) --> M[LLM + frozen protocol]

## 星数曲线

```mermaid
xychart-beta
    title "molly554/whiteboard-ai-tutor 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 582 --> 685
    line [590, 592, 594, 593, 595, 601, 607, 610, 616, 621, 627, 634, 638, 640, 644, 650, 653, 656, 659, 663, 667, 670, 676, 677, 677]
```

2026-12-04 590 → 2027-01-02 677（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5940c667b900` · [字段定义](../../DATASET.md)*

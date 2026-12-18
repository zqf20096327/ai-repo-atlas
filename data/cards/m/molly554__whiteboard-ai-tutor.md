# molly554/whiteboard-ai-tutor

⭐ 627 · HTML · MIT · 推送 2026-12-17 · [GitHub](https://github.com/molly554/whiteboard-ai-tutor) · [官网](https://molly554.github.io/whiteboard-ai-tutor/) · 组织维护 · 中文 README

**开源白板 AI 助教：模型边画边讲、学生可打断，附 LLM 基准**

项目包含两部分：一个教学协议的参考实现——LLM 以 JSON 流式输出六种绘图指令（write/line/rect/ellipse/path/erase），浏览器播放器将其渲染为手写白板动画，学生打断时应用把当前板面状态回传模型继续生成；以及一个基准——同一冻结提示词、八个学科场景、六个模型、288 次运行、64 块盲评板面，输出排行榜、延迟与成本指标。非托管应用，板面为录制回放，生成新课需自带 API key 运行 runner。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型输出 JSON 绘图指令、浏览器播放为手写白板的开源协议
- 学生打断时把板面所有对象（id/类型/包围框/文本）回传模型续画
- 6 模型 288 次运行、盲评 64 块板面的基准与排行榜
- 板面可导出 A4 横版 PDF，无需 API key 或服务端

## 适用场景

- 回放与对比不同 LLM 讲解同一问题的白板课程
- 研究教学场景中模型图形输出与文本的一致性
- 用自有 API key 生成并复现新的白板教学课程

## 场景标签

`模型评测` `教程课程` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L30: in — looks like a model capability. It isn't. It is a small protocol: the model streams drawing instructions as JSO
> L35: - **A reference implementation** of that loop: the protocol, a whiteboard player, and a runner for Claude, Gemini a
> L37: - **A benchmark** of how well they teach: same prompt, same eight scenarios (science, maths, economics), six models

## 星数曲线

```mermaid
xychart-beta
    title "molly554/whiteboard-ai-tutor 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 219 --> 664
    line [256, 359, 453, 522, 548, 556, 567, 571, 576, 580, 581, 587, 588, 590, 592, 594, 593, 595, 601, 607, 610, 616, 621, 627]
```

2026-11-19 256 → 2026-12-18 627（+371）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `d77e21632cb6` · [字段定义](../../DATASET.md)*

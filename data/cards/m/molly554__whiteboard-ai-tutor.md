# molly554/whiteboard-ai-tutor

⭐ 595 · HTML · MIT · 推送 2026-11-30 · [GitHub](https://github.com/molly554/whiteboard-ai-tutor) · [官网](https://molly554.github.io/whiteboard-ai-tutor/) · 个人维护 · 中文 README

**白板 AI 家教与 LLM 教学能力基准（6 模型 288 次生成）**

开源项目包含两部分：一个白板教学回放/生成系统的参考实现，以及一个模型教学能力基准。模型以固定 prompt 流式输出 JSON 绘图指令，浏览器播放器将其渲染为逐笔手写并配旁白，学生可打断并把当前板书回传给模型继续。基准覆盖 6 个模型、8 个场景、288 次生成、64 块盲评板书，含盲评、linter 与人工审计。回放无需 API key；生成新课需自备 OpenRouter/DeepSeek key 运行 runner。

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

- 模型流式输出 6 种 JSON 绘图操作，播放器渲染为手写动画
- 学生可打断：板书状态（id/类型/包围盒/文本）回传模型续写
- 64 块盲评板书与排行榜（盲评通过率、首笔延迟、单课成本）
- 板书可导出为 A4 横版 PDF，无需服务端

## 适用场景

- 回放并对比不同模型讲解同一问题的板书
- 自备 API key 生成新的白板课程
- 复现或扩展该 JSON 绘图协议与教学基准

## 场景标签

`模型评测` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L4: **An open-source AI tutor that teaches on a whiteboard — and a benchmark of which LLM does it best.**
> L33: - **A reference implementation** of that loop: the protocol, a whiteboard player, and a runner for Claude, Gemini a
> L38: It is not a hosted tutoring app. The player replays recorded lessons; to generate new ones, run the benchmark runne

## 星数曲线

```mermaid
xychart-beta
    title "molly554/whiteboard-ai-tutor 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 649
    line [53, 95, 137, 183, 208, 220, 256, 359, 453, 522, 548, 556, 567, 571, 576, 580, 581, 587, 588, 590, 592, 594, 593, 595, 595]
```

2026-11-12 53 → 2026-12-11 595（+542）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `61e737abd7f3` · [字段定义](../../DATASET.md)*

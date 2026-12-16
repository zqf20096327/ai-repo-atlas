# JuneYaooo/rea-toon

⭐ 391 · Python · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/JuneYaooo/rea-toon) · 个人维护 · 中文 README

**用 AI agent 拆解短剧：为什么火、剧本与分镜怎么写**

为 AI agent 设计的短剧拆解 CLI 工具，在 Claude Code、Codex 等可运行命令的 agent 中使用，输入本地视频文件或按集命名的文件夹，输出三视图页面（学习/剧本/分镜脚本，可导出 PDF）以及供 agent 后续阅读的 VIDEO.md 开放格式。工作流分镜头切分、角色表、台词归属、剧本解读、结果生成五步，情感节拍由代码统计而非模型总结，每次判断附镜头号/时间/台词/帧证据。要求具备视觉能力的模型或 OpenAI 兼容视觉 API，长系列按次计费并行处理，token 消耗较大。许可为 PolyForm Noncommercial 1.0.0，禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三视图输出：学习分析、标准剧本、逐镜头分镜脚本，均导出 PDF 与 index.html 页面
- VIDEO.md 开放格式供 agent 分层读取，无需重新观看视频
- 情感节拍由代码从逐镜头标签统计，附镜头/时间/帧证据可核对
- 支持真人剧、AI 真人剧、2D/3D 动画、条漫、解说等多种格式分别拆解

## 适用场景

- 分析一部短剧为什么火，提炼可复用的创作公式
- 从已有视频反推标准剧本与逐镜头拍摄方案
- 把拆解结果交给 agent 回答关于该剧的后续问题
- 长剧系列先试拆 5 集评估效果与成本再继续

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: A tool for learning from short dramas: why one went viral, how the script is written, how every shot is filmed.
> L29: rea-toon is built for AI agents. In Claude Code, Codex or any agent that can run commands, say:
> L39: **Vision is required.** The breakdown looks at every shot, so you need at least one of these: an agent that can see

## 星数曲线

```mermaid
xychart-beta
    title "JuneYaooo/rea-toon 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 206 --> 407
    line [222, 253, 275, 283, 284, 294, 303, 311, 324, 336, 340, 343, 345, 349, 356, 364, 365, 367, 369, 373, 377, 381, 384, 386, 391]
```

2026-11-17 222 → 2026-12-16 391（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7989baf19765` · [字段定义](../../DATASET.md)*

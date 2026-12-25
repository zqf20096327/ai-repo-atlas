# nicglazkov/Chalkboard

⭐ 28 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nicglazkov/Chalkboard) · [官网](https://chalkboard.studio/) · 个人维护

**自托管管线：一个主题生成带旁白的 Manim 数学讲解视频**

基于 LangGraph 的多 agent 管线，输入主题及可选文件/URL/GitHub 仓库，Claude 撰写脚本并事实核查，生成 Manim 场景代码并经语法/AST 守卫与无头布局预演检查， ElevenLabs/Kokoro/OpenAI 旁白按词同步动画，渲染后 Claude 复审抽样帧。每阶段带检查点与重试。通过 Web UI、CLI、REST API 或 Python SDK 在本机驱动，提供 Docker 一键部署，MIT 许可，默认渲染 720p30 可选 1080p60/4K。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LaTeX 排版与共享 preamble、Computer Modern 字体的数学公式
- 脚本事实核查 + 静态检查 + 无头布局预演 + 渲染后帧复审
- TTS 报告每个同步提示词的发音时刻，动画逐词对齐
- 设计系统（token、组件、6 种场景模板）保证视频风格一致

## 适用场景

- 把一个数学或科学概念自动做成讲解视频
- 为课程或论文材料（PDF/文档/仓库）生成动画演示
- 在自有机器上批量渲染带旁白与字幕的教学视频

## 场景标签

`多智能体` `视频生成` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Self-hosted. Claude writes and checks the script, Manim draws it, a narrator reads it in sync.
> L24: Chalkboard is a pipeline of Claude agents built on LangGraph. Give it a topic, and optionally files, URLs or a GitH
> L69: The steps from research through narration are a LangGraph state machine (`pipeline/graph.py`). Each validator eithe

## 星数曲线

```mermaid
xychart-beta
    title "nicglazkov/Chalkboard 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 22 --> 29
    line [23, 24, 25, 26, 27, 28, 28]
```

2026-11-26 23 → 2026-12-25 28（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3e014a4a8ece` · [字段定义](../../DATASET.md)*

# icip-cas/PPTAgent

⭐ 5,326 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/icip-cas/PPTAgent) · [官网](https://arxiv.org/abs/2501.03936) · 组织维护 · 中文 README

**让编码 agent 生成并可视化审校可编辑 PPT 的技能/框架**

以 Claude Code、Codex CLI、OpenCode 技能形式安装的演示文稿生成框架：agent 撰写幻灯片、渲染为图像后由视觉模型审校并修订，输出可编辑的 answer.pptx 与 HTML 源文件、预览及审校报告。提供两种配置：原生多模态模型同时担任撰写与审校，或文本模型搭配外部视觉模型审校。依赖 uv、npm、LibreOffice、Playwright Chromium；旧版运行时经 pip 安装（v1.1.39），另有 MCP server 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 作为 Skill 注册到 Claude Code / Codex CLI / OpenCode 使用
- 撰写-渲染-视觉审校-修订的闭环流程，输出可编辑 PPTX
- 原生多模态与外部视觉审校两种模式，经 config.yaml 切换
- 提供 doctor 自检命令与 MCP server 支持

## 适用场景

- 在编码 agent 会话中直接生成并迭代修改演示文稿
- 需要产出可编辑 PPTX 而非图片式幻灯片的场景
- 用外部视觉模型对渲染后的幻灯片做版式审校

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: > **PPTAgent Skill for Claude Code, Codex & OpenCode Now Available!**
> L10: > Create, revise, and visually review editable PowerPoint decks with your coding agent.
> L14: |Setup|Who writes the slides?|Who reviews the rendered slides?|

## 星数曲线

```mermaid
xychart-beta
    title "icip-cas/PPTAgent 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5250 --> 5331
    line [5256, 5259, 5263, 5265, 5268, 5272, 5274, 5277, 5278, 5282, 5289, 5296, 5295, 5298, 5299, 5301, 5304, 5311, 5313, 5315, 5318, 5325]
```

2026-11-19 5,256 → 2026-12-18 5,325（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6730967d8491` · [字段定义](../../DATASET.md)*

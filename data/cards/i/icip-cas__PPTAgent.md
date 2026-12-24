# icip-cas/PPTAgent

⭐ 5,341 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/icip-cas/PPTAgent) · [官网](https://arxiv.org/abs/2501.03936) · 组织维护 · 中文 README

**让编码 Agent 生成并可视化审阅可编辑 PPT 的技能框架**

PPTAgent 以 Skill 形式接入 Claude Code、Codex CLI、OpenCode 等编码 Agent，用于创建、修改并对渲染后的幻灯片进行视觉审阅，最终导出可编辑的 PPTX。支持两种配置：原生多模态模型同时负责写稿与看图复审，或文本模型搭配外部视觉审阅模型（OpenAI 兼容 API）。运行依赖 uv、npm、LibreOffice 与 Chromium；历史版本提供 pip 包、Web UI 与 Docker Compose，并附 EMNLP 2025 / ACL 2026 论文复现基线。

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

- 以 Skill 注册进 Claude Code / Codex / OpenCode 三类编码 Agent
- 渲染幻灯片后由同模型或外部视觉模型进行视觉审阅并迭代
- 导出可编辑 PPTX 及 HTML 源、预览与审阅报告
- 提供 MCP server 支持与沙箱化 Agent 环境（20+ 工具，DeepPresenter 版本）

## 适用场景

- 在编码 Agent 中用自然语言生成并迭代修改演示文稿
- 对生成的幻灯片做渲染截图层面的视觉检查
- 复现 PPTAgent / DeepPresenter 论文实验

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L8: > **PPTAgent Skill for Claude Code, Codex & OpenCode Now Available!**
> L10: > Create, revise, and visually review editable PowerPoint decks with your coding agent.
> L121: Choose this if your agent cannot view images or you want a second model to review the deck. Keep your authoring mo

## 星数曲线

```mermaid
xychart-beta
    title "icip-cas/PPTAgent 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5266 --> 5347
    line [5272, 5274, 5277, 5278, 5282, 5289, 5296, 5295, 5298, 5299, 5301, 5304, 5311, 5313, 5315, 5318, 5325, 5326, 5330, 5331, 5335, 5338, 5341]
```

2026-11-25 5,272 → 2026-12-24 5,341（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ce619351e307` · [字段定义](../../DATASET.md)*

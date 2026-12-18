# icip-cas/PPTAgent

⭐ 5,325 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/icip-cas/PPTAgent) · [官网](https://arxiv.org/abs/2501.03936) · 组织维护 · 中文 README

**面向编程 Agent 的 PPT 生成技能：创建并审阅可编辑幻灯片**

PPTAgent 是一个以 Agent 方式生成 PowerPoint 的项目，现以 Skill 形式注册到 Claude Code、Codex CLI 与 OpenCode 等编码 Agent 中使用。用户在会话中下发自然语言请求，Agent 生成幻灯片并渲染图像，可接入多模态视觉模型（如 deepseek-v4-flash-vision）作为审阅者，最终导出可编辑的 PPTX、HTML 源文件与审阅报告。运行依赖 uv、npm、LibreOffice（及 macOS 上的 Chrome）。项目含 EMNLP 2025 论文 PPTAgent 与 ACL 2026 论文 DeepPresenter，旧版本提供论文复现路径。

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

- 以 Skill 形式注册到 Claude Code、Codex CLI 与 OpenCode
- 多模态视觉模型作为审阅者对渲染幻灯片做视觉检查
- 导出可编辑 PPTX、HTML 源文件、预览与审阅报告
- 提供 MCP server 支持（v1.1.37 起）与沙箱 Agent 环境（DeepPresenter）

## 适用场景

- 让编程 Agent 根据需求生成并迭代修改演示文稿
- 复现 PPTAgent/DeepPresenter 论文的实验结果
- 接入自有多模态模型做幻灯片的视觉审阅

## 场景标签

 · 领域:办公文档自动化/LLM Agent

## 证据(README 行号)

> L8: > **PPTAgent Skill for Claude Code, Codex & OpenCode Now Available!**
> L10: > Create, revise, and visually review editable PowerPoint decks with your coding agent.
> L127: Atria writes the slides through the text workflow; `deepseek-v4-flash-vision` reviews the rendered images. The ski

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e3dc543c6d4a` · [字段定义](../../DATASET.md)*

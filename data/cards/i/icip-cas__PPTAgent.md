# icip-cas/PPTAgent

⭐ 5,318 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/icip-cas/PPTAgent) · [官网](https://arxiv.org/abs/2501.03936) · 组织维护 · 中文 README

**让编码 agent 生成并视觉审校可编辑 PPT 的技能框架**

PPTAgent 是一个以 agent 方式生成演示文稿的框架，当前形态为面向 Claude Code、Codex CLI、OpenCode 的技能包：由编码 agent 编写幻灯片，外部多模态视觉模型对渲染结果进行审校，最终导出可编辑的 PPTX、HTML 源文件、预览与审阅报告。依赖 uv、npm、LibreOffice 与 Chrome（macOS）完成渲染转换，提供 doctor 命令检查安装。项目源自 EMNLP 2025 论文，另有 DeepPresenter 代码版本与 MCP server 支持。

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

- 以 Claude Code/Codex/OpenCode 技能形式注册使用
- 多模态视觉模型作为审校者对渲染幻灯片做视觉评审
- 导出可编辑 PPTX 与 HTML 源文件，输出审阅报告
- 提供 MCP server 支持（v1.1.37）

## 适用场景

- 在编码 agent 会话中生成并迭代修改演示文稿
- 将研究论文或资料整理为可编辑幻灯片
- 复现 PPTAgent/DeepPresenter 论文实验

## 场景标签

`编码 Agent` `多模态` · 领域:编码与开发

## 证据(README 行号)

> L8: > **PPTAgent Skill for Claude Code, Codex & OpenCode Now Available!**
> L30: - **[2026/09]** 🧩 Released **PPTAgent Skill** for **Claude Code, Codex & OpenCode** — create, visually review, and 
> L167: Use the pptagent skill to create a 6-slide presentation about how our

## 星数曲线

```mermaid
xychart-beta
    title "icip-cas/PPTAgent 星数(近 23 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16"]
    y-axis "stars" 5243 --> 5321
    line [5249, 5251, 5256, 5259, 5263, 5265, 5268, 5272, 5274, 5277, 5278, 5282, 5289, 5296, 5295, 5298, 5299, 5301, 5304, 5311, 5313, 5315, 5315]
```

2026-11-17 5,249 → 2026-12-16 5,315（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0835454ac0d6` · [字段定义](../../DATASET.md)*

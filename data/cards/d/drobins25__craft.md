# drobins25/craft

⭐ 74 · Shell · MIT · 推送 2026-11-26 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：以问答驱动功能的规划、构建与测试**

Craft 以 Claude Code 插件形式运行，通过 /craft:annotate、/craft:mockup、/craft:dial 三个命令让用户在浏览器实况页面上用图钉标注需求并即时看到变化；写文件操作被 Write Gate 门控，代码库在用户批准前保持只读（shell 命令不在门控范围内）。提供决策记忆（/craft:decisions）、品味引擎（loved 标记扩散为 design tokens）、浏览器驱动的 QA（/craft:analyze qa）以及跨会话的项目笔记。安装通过 Claude Code 插件市场完成。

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

- Write Gate：Write/Edit 工具在用户开启通道前保持阻止，每窗口独立门控
- 三命令工作流：annotate 实况标注、mockup 三选一收敛、dial A/B/C/D 面板微调
- 决策记忆与品味引擎：loved 标记积累后提议扩散为 tokens.yaml 设计标准
- 浏览器驱动的 QA，确认的发现自动归档到 /craft:bugs

## 适用场景

- 在真实运行页面上以图钉标注方式迭代前端设计
- 让 Claude Code 在代码库只读保护下规划并构建功能
- 把已认可的设计决策沉淀为 tokens 供后续构建遵循

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L27: Claude's Write and Edit tools stay gated until you open a channel: a planned story, an investigated fix, a live twe
> L32: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-29"]
    y-axis "stars" 68 --> 75
    line [69, 70, 69, 73, 74, 74]
```

2026-10-27 69 → 2026-11-29 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3ebdea264306` · [字段定义](../../DATASET.md)*

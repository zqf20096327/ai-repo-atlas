# 0xTres/diagram-architect

⭐ 3 · Python · 推送 2026-12-15 · [GitHub](https://github.com/0xTres/diagram-architect) · 个人维护

**让 AI Agent 按标准生成技术图表的技能包**

一个遵循 SKILL.md 标准的 Agent Skill，兼容 Antigravity 等编码/架构 Agent。它使 AI Agent 能够设计、编写、校验、自动布局并视觉校验符合 UML 2.5.1、C4、DFD、ERD、ISO 5807、BPMN 等标准的技术图表。核心机制是按图表类型路由到不同渲染引擎（draw.io/D2/PlantUML/Mermaid/Graphviz），配合 ELK 自动布局、WCAG/Okabe-Ito 无障碍配色、静态 lint 与最多 3 轮的多模态视觉审核闭环。安装方式为 git clone 到 Agent 的 skills 目录，需另行安装本地图表引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按图表类型路由到 draw.io/D2/PlantUML/Mermaid/Graphviz 等引擎的任务策略
- 5 阶段闭环工作流：语义规划、工具探测、合规编写、编译/lint、视觉审核（最多 3 轮）
- WCAG 2.1 对比度与 Okabe-Ito 色盲安全配色，支持阿拉伯语 RTL
- 提供 validate_diagram.py、render_diagram.sh、check_palette_contrast.py 等脚本

## 适用场景

- 让 AI Agent 生成符合 C4/UML/BPMN 标准的架构图与流程图
- 为需要无障碍配色的技术文档生成图表
- 在 Git 工作流中以代码形式维护图表（diagrams-as-code）

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: A production-grade AI Agent Skill (`SKILL.md` standard — compatible with **Antigravity** and any `SKILL.md`-compatib
> L25: Instead of forcing one language onto every diagram, the skill routes each notation to its highest-accuracy engine:
> L45: 2. **Stage 2 — Toolchain Probe & Engine Selection**: Check locally installed binaries (`drawio`, `d2`, `plantuml`, 

## 星数曲线

```mermaid
xychart-beta
    title "0xTres/diagram-architect 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `15065d2435e8` · [字段定义](../../DATASET.md)*

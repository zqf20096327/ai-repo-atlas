# NJU-SOARLAB/soar-devflow

⭐ 13 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/NJU-SOARLAB/soar-devflow) · [官网](https://soar-lab.org/soar-devflow/) · 组织维护 · 中文 README

**面向大项目开发的飞书进度管理与 VitePress 文档工作流**

南京大学 SOARLAB 发布的一套开发工作流，包含飞书过程管理（任务清单、多维表格、看板与双时间轴甘特图、交付群通知）和 VitePress 文档站两个模块，可单独或组合使用。以 Agent Skills 形式分发，提供交互式安装引导、任务同步与文档检查脚本，并内置供 Claude Code / Codex / Cursor 等编码 Agent 直接执行的 5 步配置说明。安装需 Python ≥3.10，飞书模块需 lark-cli，文档站需 Node ≥18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 飞书任务自动同步多维表格，汇总页含交互式看板与双时间轴甘特图（AI 开发与人工验收时间分开）
- 以 Agent Skills 形式提供安装、任务、文档三个 skill，含 dry-run 保护与隐私扫描脚本
- 文档工作流含写作模板、自动网页截图打标号工具、防断链/缺图/章节不对应的检查脚本
- README 内置给 Coding Agent 的自动化配置执行说明

## 适用场景

- 多人多 Agent 协作的大项目中统一管理任务进度与验收时间
- 在代码库里沉淀可跑通的上手教程与接口规范
- 让 Claude Code 等编码 Agent 自动把整套流程配置进现有仓库

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: **SOAR DevFlow** 是南京大学 SOARLAB 在做机器人复杂系统 Vibe 开发时磨出来的一套工作流，把**过程管理**和**技术文档**两件事串在了一起：
> L37: 最省事的办法：不用自己翻配置文档，直接把下面这句话发给你的 **Claude Code / Codex / Antigravity / Cursor**。它会读本文档后半段的安装说明，问你几个问题，然后自动把整套流程配好：

## 星数曲线

```mermaid
xychart-beta
    title "NJU-SOARLAB/soar-devflow 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 14
    line [3, 10, 12, 13, 13]
```

2026-12-02 3 → 2026-12-26 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `4abb3eb04faa` · [字段定义](../../DATASET.md)*

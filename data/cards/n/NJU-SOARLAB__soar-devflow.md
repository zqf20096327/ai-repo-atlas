# NJU-SOARLAB/soar-devflow

⭐ 13 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/NJU-SOARLAB/soar-devflow) · [官网](https://soar-lab.org/soar-devflow/) · 组织维护 · 中文 README

**给大项目开发团队提供的进度管理与技术文档工作流**

南京大学 SOARLAB 发布的一套工作流工具，把过程管理与结果文档管理拆分：过程管理落在飞书（任务、多维表格、看板与双时间轴甘特图、交付通知），结果文档提供 VitePress 独立文档站与本地 Markdown + 飞书结果文档树两种模式，两者通过检查脚本隔离。以 Agent Skills 形式分发，可由 Claude Code/Codex 等编码代理读取安装说明并交互式完成配置；也可通过仓库内 Python 脚本手动安装。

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

- 飞书过程管理：任务同步多维表格、HTML5 看板与双时间轴甘特图、群交付通知
- 结果文档双模式：VitePress 独立文档站或本地 Markdown + 飞书结果文档树
- 以 Agent Skills 分发，提供面向编码代理的 5 步自动配置说明
- check_docs.py / privacy_scan.py 等自动检查脚本

## 适用场景

- 多人多 Agent 大型项目的过程进度管理与验收追踪
- 为大型开源项目搭建 VitePress 技术文档站
- 科研或内部项目用本地 Markdown + 飞书沉淀技术文档

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: **SOAR DevFlow** 是南京大学 SOARLAB 在做机器人复杂系统 Vibe 开发时磨出来的一套工作流，把**过程管理**和**结果文档管理**清晰拆开、又能顺手串起来：
> L30: - **过程管理留在飞书，清清楚楚**：大需求建飞书任务，日常小修统一记一条滚动日志。每个任务配一篇文档，记清楚需求原话、改了哪个 commit、测了什么、还差什么人工确认。脚本会自动同步到多维表格，并在汇总页嵌入交互式看板和**
> L39: 最省事的办法：不用自己翻配置文档，直接把下面这句话发给你的 **Claude Code / Codex / Antigravity / Cursor**。它会读本文档后半段的安装说明，问你几个问题，然后自动把整套流程配好：

## 星数曲线

```mermaid
xychart-beta
    title "NJU-SOARLAB/soar-devflow 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-25", "2027-01-01"]
    y-axis "stars" 2 --> 14
    line [3, 10, 12, 13, 13]
```

2026-12-03 3 → 2027-01-01 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `09b74c539625` · [字段定义](../../DATASET.md)*

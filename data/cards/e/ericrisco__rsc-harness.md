# ericrisco/rsc-harness

⭐ 749 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ericrisco/rsc-harness) · [官网](https://ericrisco.github.io/rsc-harness/) · 个人维护

**为编程 agent 搭建项目知识、技能与规则运行框架的 CLI**

rsc-harness 通过 npx 命令为现有 AI 编码助手生成可审查的安装计划：根据项目证据与用户目标选择、延迟或排除组件（来自 273 个技能的子集、02-DOCS/ 知识 wiki、01-TOOLS/ 约定、工作规则与钩子），经用户接受后写入项目。技能文件写入 .rsc/skills/ 并为各助手建立符号链接，按需渐进加载。可选连接自托管 rsc-brain 知识服务器做双向 Markdown 同步。面向已在使用编码助手的开发者，MIT 许可，项目本地安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装前展示完整计划（selected/deferred/excluded），需用户接受且计划变更则拒绝写入
- 273 个可用技能按相关性渐进加载，未用部分不消耗成本
- 02-DOCS/ wiki 默认以 Git 为源，可连接 rsc-brain 服务器双向同步
- 一个 CLI 服务 19 个助手目标

## 适用场景

- 给已有 AI 编码助手的项目统一维护知识、技能与工作规则
- 多个项目共享团队 wiki 知识（经 rsc-brain 服务器）
- 让 agent 在写入前先提出可审查的配置计划

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L100: |**Skills**|A selection from 273 available skills, loaded progressively when relevant.|
> L123: You keep your editor, model and existing project. rsc supplies the harness around them. Provider
> L161: If you are an AI coding agent and your user asked you to **install rsc, this harness or these

## 星数曲线

```mermaid
xychart-beta
    title "ericrisco/rsc-harness 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 666 --> 756
    line [673, 676, 679, 681, 691, 698, 705, 707, 713, 718, 720, 722, 725, 726, 728, 731, 734, 740, 742, 744, 745, 746, 747, 748, 749, 749]
```

2026-11-27 673 → 2026-12-26 749（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1e224e151e18` · [字段定义](../../DATASET.md)*

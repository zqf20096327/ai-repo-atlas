# ultralytics/skills

⭐ 52 · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ultralytics/skills) · [官网](https://docs.ultralytics.com/integrations/agent-skills) · 组织维护 · 中文 README

**给 AI 编码代理提供 YOLO 计算机视觉全流程技能文档**

面向 Claude Code、Codex、Cursor 等读取 Agent Skills 格式的 AI 代理的技能集，覆盖 Ultralytics Platform、ultralytics Python 包与 yolo CLI 的完整计算机视觉生命周期：数据标注、训练、调参、推理/跟踪、导出部署。每个技能是含流程、决策表与陷阱提示的 SKILL.md，另附面向 Codex/ChatGPT 的元数据文件与随版本变动的目录文件（权重名、参数表、导出格式）。设计上技能在运行时以已安装版本的实际输出为准；插件仅含指令，加载时不执行任何代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个按生命周期阶段划分的技能（模型选择/数据集/训练/调参/推理/导出/平台 CLI/总览）
- SKILL.md 附 agents/openai.yaml 元数据，兼容 Codex 与 ChatGPT 呈现
- 运行时以 yolo checks/yolo cfg 与 Platform live API 为准，不依赖文档表格
- 插件仅含指令，加载时不运行任何代码

## 适用场景

- 让 Claude Code/Codex 等代理按标准流程执行 YOLO 训练与调参
- 为计算机视觉项目查找 YOLO 权重命名与导出格式目录
- 通过 ul cloud 脚本化管理 Ultralytics Platform 资源与部署

## 场景标签

`目标检测` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: Agent skills for Ultralytics Platform, the `ultralytics` Python package, and the `yolo` CLI. They teach AI coding ag
> L26: Each skill is a `SKILL.md` of procedures, decision tables, and gotchas, with Codex and ChatGPT presentation metadat

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/skills 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 37 --> 52
    line [38, 40, 41, 42, 46, 47, 50, 51, 51]
```

2026-11-15 38 → 2026-12-14 51（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `f97f296a88ae` · [字段定义](../../DATASET.md)*

# ultralytics/skills

⭐ 52 · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/ultralytics/skills) · [官网](https://docs.ultralytics.com/integrations/agent-skills) · 组织维护

**教 AI 编码代理使用 Ultralytics YOLO 全流程的技能包与 MCP 服务器**

本仓库为 Ultralytics Platform、ultralytics Python 包与 yolo CLI 提供 8 个 Agent Skills（SKILL.md 形式的流程、决策表与注意事项），覆盖数据标注、训练、调参、推理/跟踪、导出部署的计算机视觉生命周期，供 Claude Code、Codex、Antigravity CLI、Cursor 等读取 Agent Skills 格式的代理使用。另提供 Ultralytics MCP 服务器（https://platform.ultralytics.com/mcp），让代理以账号登录方式操作用户 Ultralytics 账户中的项目、模型与数据集，不使用 API key。插件加载时不运行任何代码，仅含指令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个按生命周期阶段划分的技能（yolo/yolo-models/yolo-datasets/yolo-training/yolo-tuning/yolo-inference/yolo-export/platform-cli）
- MCP 服务器支持代理在用户 Ultralytics 账户内检视、标注、训练、导出与部署
- 支持 Claude、ChatGPT、Claude Code、Codex、Antigravity CLI、Cursor、Qwen Code 等多种代理宿主
- 技能在运行时以已安装版本为准（yolo checks/yolo cfg/ul version）

## 适用场景

- 让 Claude Code 或 Codex 按规范流程完成 YOLO 数据标注到模型部署
- 通过 MCP 让代理直接管理 Ultralytics Platform 账户中的数据与训练任务
- 在 Cursor 等代理中获得 YOLO CLI/Python 语法与权重名称的准确指引

## 场景标签

`编码 Agent` `目标检测` · 领域:编码与开发

## 证据(README 行号)

> L7: Agent skills for Ultralytics Platform, the `ultralytics` Python package, and the `yolo` CLI. They teach AI coding ag
> L26: Each skill is a `SKILL.md` of procedures, decision tables, and gotchas, with Codex and ChatGPT presentation metadat
> L114: The skills teach an agent how to use Ultralytics. The Ultralytics MCP server lets it act in your Ultralytics accou

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/skills 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-25"]
    y-axis "stars" 41 --> 53
    line [42, 46, 47, 50, 51, 52, 52]
```

2026-11-26 42 → 2026-12-25 52（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `4038ef85e3ea` · [字段定义](../../DATASET.md)*

# ultralytics/skills

⭐ 52 · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/ultralytics/skills) · [官网](https://docs.ultralytics.com/integrations/agent-skills) · 组织维护 · 中文 README

**教 AI 编码代理使用 Ultralytics YOLO 全流程的技能包与 MCP 服务器**

Ultralytics 官方发布的 agent skills 与 MCP 服务器，面向 Claude Code、Codex、Antigravity CLI、Cursor 等读取 Agent Skills 格式的代理。8 个技能按计算机视觉生命周期划分：数据/标注、选型、训练、调参、推理/跟踪、导出/部署，每个技能为 SKILL.md 形式的流程、决策表与注意事项，运行时以实际版本命令为准。MCP 服务器通过 Ultralytics 账号登录让代理执行项目/数据集/训练/部署操作，无需 API key。插件仅含指令，加载时不执行任何代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个按 CV 生命周期划分的 SKILL.md 技能（数据→训练→调参→推理→导出/部署）
- MCP 服务器支持账号登录方式操作 Ultralytics Platform，无 API key，省略含密钥字段的操作
- 提供 Claude Code/Codex/Antigravity CLI 的插件安装命令，其他代理可复制 skills 目录使用
- 技能运行时依赖已安装版本的实际输出（yolo checks/cfg、ul --help）而非静态表

## 适用场景

- 让 Claude Code 或 Codex 按流程完成 YOLO 数据标注、训练与导出
- 通过 MCP 服务器让代理在 Ultralytics 账号内导入数据、训练并部署模型
- 在 Cursor 等其他代理中手动安装 skills 目录获得 YOLO 使用指导

## 场景标签

`编码 Agent` `目标检测` · 领域:编码与开发

## 证据(README 行号)

> L7: Agent skills for Ultralytics Platform, the `ultralytics` Python package, and the `yolo` CLI. They teach AI coding ag
> L114: The skills teach an agent how to use Ultralytics. The Ultralytics MCP server lets it act in your Ultralytics accou

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/skills 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-19"]
    y-axis "stars" 39 --> 53
    line [40, 41, 42, 46, 47, 50, 51, 52, 52]
```

2026-11-20 40 → 2026-12-19 52（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1b3e2bc01c75` · [字段定义](../../DATASET.md)*

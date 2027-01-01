# ultralytics/skills

⭐ 53 · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ultralytics/skills) · [官网](https://docs.ultralytics.com/integrations/agent-skills) · 组织维护 · 中文 README

**给 AI 编码 agent 提供 YOLO 视觉全流程技能的插件与 MCP 服务器**

Ultralytics 官方发布的 agent skills 与 MCP 服务器，教 Claude Code、Codex、Antigravity CLI、Cursor 等 agent 完整计算机视觉流程：数据/标注→训练→调参→推理/跟踪→导出/部署。8 个按生命周期划分的 SKILL.md 含流程、决策表与注意事项，版本易变目录放在伴随文件中；MCP 服务器让 agent 在 Ultralytics 账户内操作项目、模型、数据集，通过账户登录授权而非 API key。插件仅含指令文本，加载时不执行任何代码。依赖 Python>=3.8 与 PyTorch>=1.8 的 ultralytics 包。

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

- 8 个按生命周期阶段划分的技能（模型选择/数据/训练/调参/推理/导出/Platform CLI）
- MCP 服务器以账户登录授权，无需创建 API key，省略涉及密钥的 REST 操作
- 技能运行时以安装版本的 yolo checks/cfg 输出为准，不硬编码目录
- 提供 Claude Code、Codex、Antigravity CLI 的插件安装命令与 ChatGPT/Claude 插件目录入口

## 适用场景

- 让 Claude Code/Codex 等编码 agent 按 YOLO 语法完成训练与导出
- 在 Ultralytics Platform 账户中由 agent 代为标注数据、训练与部署模型
- 为团队编写基于 Agent Skills 格式的视觉工作流脚本

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: Agent skills for Ultralytics Platform, the `ultralytics` Python package, and the `yolo` CLI. They teach AI coding ag
> L114: The skills teach an agent how to use Ultralytics. The Ultralytics MCP server lets it act in your Ultralytics accou

## 星数曲线

```mermaid
xychart-beta
    title "ultralytics/skills 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-15", "2027-01-01"]
    y-axis "stars" 41 --> 54
    line [42, 46, 47, 50, 51, 52, 53]
```

2026-12-02 42 → 2027-01-01 53（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `645cecb2ecfc` · [字段定义](../../DATASET.md)*

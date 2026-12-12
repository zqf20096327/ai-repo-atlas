# langchain-ai/smithtune

⭐ 36 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/langchain-ai/smithtune) · 组织维护

**从 LangSmith 轨迹微调模型的 CLI 工具**

LangSmith 微调命令行工具：读取 LangSmith 中记录的 agent 轨迹，经筛选、可选 council 审查、数据准备（80/10/10 切分）后，在 Fireworks、Baseten 或 Tinker 上执行训练与评估，比较基座与微调模型，并可选部署端点。以 uv 安装的 CLI 提供，配套可安装给 Claude Code、Cursor 等编程 agent 的 skill 以驱动全流程；付费操作需 --confirm，首个工作流需交互式确认数据权利。项目自述为早期 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 LangSmith tracing 项目拉取轨迹并构建训练数据集
- 可选 agent council 按用户 rubric 审查轨迹（多数决保留）
- 支持 Fireworks/Baseten/Tinker 三家训练后端与多款开源模型
- 训练后自动用最低验证损失 checkpoint 与基座模型对比评估

## 适用场景

- 把 LangSmith 里记录的 agent 运行轨迹转成 SFT 训练数据
- 用编程 agent 驱动从数据准备到部署的完整微调流程
- 对同一数据集在多家训练后端上训练并比较模型表现

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: The **LangSmith Fine-Tuning CLI**. Fine-tune models using agent trajectories
> L5: in LangSmith, then optionally deploy an endpoint for your application.
> L13: Install the CLI with uv:

## 星数曲线

```mermaid
xychart-beta
    title "langchain-ai/smithtune 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-23", "2026-12-10", "2026-12-12"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-13 33 → 2026-12-12 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `070783bf06d0` · [字段定义](../../DATASET.md)*

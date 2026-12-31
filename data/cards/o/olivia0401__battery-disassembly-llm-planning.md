# olivia0401/battery-disassembly-llm-planning

⭐ 21 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/olivia0401/battery-disassembly-llm-planning) · 个人维护

**科研仓库：LLM 生成电池拆解机器人 ROS 2 动作及评估**

Gradio 应用将自然语言拆解指令转为经校验的 Kinova Gen3 机械臂 ROS 2 / MoveIt 2 动作；评估代码含 5 个研究问题、Wilson 置信区间、Holm 校正的 McNemar 检验、无泄漏 RAG 切分及含 16 条应拒答指令的测试集。README 记录 RAG 将精确匹配率从 44.1% 提至 52.9%，文本校验器在 80 条不安全指令中仅捕获 2 条，并声明未做物理机器人验证，结果来自脚本化试验与仿真执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言指令到 ROS 2 / MoveIt 2 动作的生成与校验流程
- 统计评估代码：Wilson CI、McNemar+Holm 校正、无泄漏 RAG 切分
- 包含应拒答样本的安全测试集（34 条中 16 条应拒绝）
- README 明确记录安全召回率的修正数值

## 适用场景

- 复现电池拆解场景下的 LLM 动作规划评估
- 研究自然语言到机器人动作的 RAG 增强
- 运行包含拒答样本的安全评估基准

## 场景标签

`模型评测` `RAG` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3: A Gradio app turns natural-language disassembly requests into validated ROS 2 / MoveIt 2 actions for a Kinova Gen3 a
> L10: - Simulated MoveIt execution succeeded for 17 of 18 achievable commands. No physical-robot validation is claimed.
> L21: The full robot system requires ROS 2, MoveIt 2 and the Kinova/Robotiq setup; see `README` sections in `src/` and `e

## 星数曲线

```mermaid
xychart-beta
    title "olivia0401/battery-disassembly-llm-planning 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 22
    line [11, 13, 14, 16, 19, 20, 21, 21]
```

2026-12-10 11 → 2026-12-31 21（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `5c3d2b3c811a` · [字段定义](../../DATASET.md)*

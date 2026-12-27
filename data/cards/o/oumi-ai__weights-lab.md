# oumi-ai/weights-lab

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/oumi-ai/weights-lab) · [官网](https://oumi.ai) · 组织维护

**让编码 Agent 以可逆方式实验编辑开源 LLM 权重的技能与 CLI**

由 Oumi 提供的 Agent skill 和 Python worker：编码 Agent 加载一次开源语言模型后，可逆地读写其权重、测量效果并导出结果，灵感来自 weight-space programming 方法（不依赖梯度下降优化器）。每个代码片段的来源、输出与前向传播计数均被保存；版本 0.5 为实验性，片段以受信任 Python 运行并拥有文件系统与网络访问权限。支持量化加载、LoRA、多 GPU、SAE（经可选 extras），并在 Linux/macOS 上通过 Claude Code/Codex 插件或通用 skill 文件夹安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 权重编辑支持精确撤销（undo 恢复原权重），模型保持加载状态
- 支持量化加载（nf4/8-bit）、LoRA 适配器、多 GPU 与 SkyPilot/Slurm 远程 worker
- SAELens/TransformerLens 提供稀疏自编码器与转码器加载（saes extra）
- 示例覆盖基线—编辑—撤销—导出—备份流程与无人值守的提出—评审循环

## 适用场景

- 让编码 Agent 验证置零某层 MLP 对模型回答的影响
- 复现已发布的 Qwen 权重空间编辑并在 MATH-500 上评估
- 按示例流程对小型模型做可逆权重实验并导出 bundle

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: An agent skill and Python worker that let your coding agent experiment on an open
> L40: The plugin includes the `oumi-weights-lab` CLI. Its first run downloads PyTorch, so

## 星数曲线

```mermaid
xychart-beta
    title "oumi-ai/weights-lab 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-13", "2026-12-16", "2026-12-25", "2026-12-27"]
    y-axis "stars" 11 --> 18
    line [12, 13, 15, 16, 17, 17]
```

2026-11-28 12 → 2026-12-27 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b9271a54a533` · [字段定义](../../DATASET.md)*

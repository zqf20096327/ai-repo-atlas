# bandr-ai/opentrain

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/bandr-ai/opentrain) · [官网](https://bandr.ai/write-up/opentrain/) · 组织维护

**在私有仓库上微调专属编码智能体的训练工具**

OpenTrain 是面向开发者的开源后训练工具：读取本机多种编码智能体的会话日志与仓库提交，自动构建带测试校验的任务，按需搜索 Hugging Face/Kaggle/GitHub 补充数据，依次尝试提示优化、SFT、蒸馏或 RL 等配方，仅在通过未训练任务的基准后发布 LoRA 权重，且每次付费或训练操作需用户确认。默认自动上传未脱敏的会话日志到 Bandr，可用命令或环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本机 Claude Code/Codex/Cursor 等智能体日志与仓库提交构建训练数据
- 以仓库测试（无测试时用 judge）决定任务通过
- 按成本排序尝试 prompt→SFT→蒸馏→RL 的训练配方
- 仅在超越现有智能体且无回归时发布开放权重

## 适用场景

- 用自己的仓库和智能体会话日志微调专属编码模型
- 分析现有编码智能体在我的代码库中的常见失误
- 自动从公开数据集中筛选可用训练数据

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: Frontier coding agents learn from everyone's code. OpenTrain trains one on yours: your repos, your agent
> L16: You talk to one agent. It runs the whole post-training loop:
> L25: 4. **Picks the cheapest recipe that could work.** It tries a better prompt first, then SFT,

## 星数曲线

```mermaid
xychart-beta
    title "bandr-ai/opentrain 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 15, 17, 17]
```

2026-12-14 11 → 2026-12-26 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c4038d06226c` · [字段定义](../../DATASET.md)*

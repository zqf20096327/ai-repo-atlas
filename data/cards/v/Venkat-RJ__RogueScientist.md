# Venkat-RJ/RogueScientist

⭐ 3 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Venkat-RJ/RogueScientist) · [官网](https://venkat-rj.github.io/RogueScientist/) · 个人维护

**面向研究者的多模型多机器并行 AI 科研实验室终端工具**

在终端中运行的多 agent 科研工具：用户给出一句带度量指标的目标后，选定模型作为 lead，将 GPT、Claude、Gemini、Grok 及免费模型作为子 agent 并行探索不同研究路径，任务由 compute manager 分配到本机、Kaggle、Colab、Hugging Face 等算力上运行，Board 记录每次尝试的得分与证据。面向可量化目标的研究场景，如 Kaggle 竞赛、模型训练、科学问题求解。仅支持 macOS 与 Ghostty 终端，README 标注为 developer preview，默认 allow-all 权限模式允许 agent 无确认执行操作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- lead 模型协调多个 LLM 作为子 agent 并行探索研究路径并记录得分
- compute manager 在本机与 Kaggle/Colab/Hugging Face 云端之间分配任务
- 提供离线示例运行（不调用模型或云服务）
- Board 与 Analytics 页面记录尝试、证据与探索空间

## 适用场景

- 针对 Kaggle 竞赛方案优化评分指标
- 并行测试多个模型对同一科学问题的求解路径
- 利用已有订阅与闲置算力跑实验

## 场景标签

`多智能体` `科研工具` `模型训练` · 领域:Agent 开发

## 证据(README 行号)

> L10: time. **Rogue Scientist runs every model and every computer you have on the
> L33: The lead plans and keeps score. Each sub agent explores a research path of
> L98: This is a macOS developer preview. Start in a project you can restore.

## 星数曲线

```mermaid
xychart-beta
    title "Venkat-RJ/RogueScientist 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f751a803ac3c` · [字段定义](../../DATASET.md)*

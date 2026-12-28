# yonatantussa/chainofexperience

⭐ 10 · Python · MIT · 推送 2026-02-21 · [GitHub](https://github.com/yonatantussa/chainofexperience) · 个人维护

**从人机交互轨迹学习预测 AI agent 何时需人工介入的研究框架**

一个研究项目：记录 agent 浏览会话中的 UI 状态（DOM、截图、可交互元素）与用户介入/纠正事件，构建干预模式数据集；用对比学习训练多模态经验编码器（CLIP 视觉、动作序列 transformer、页面状态）与二分类干预预测器，并输出 Accuracy/Precision/Recall/F1/ROC AUC 等评估指标。agent 本体基于 LangGraph 与异步 Playwright，采用 ReAct 模式，录制 MP4 视频并以 SQLite 记录任务日志。面向研究者做 agent 自主性实验。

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

- 记录用户介入与纠正事件，构建失败模式训练数据
- 多模态经验编码器：CLIP 视觉 + 动作序列 transformer + DOM/无障碍树状态
- 对比学习训练干预预测器，输出 Accuracy/F1/ROC AUC 等指标
- MP4 录制（可见光标）与 SQLite 任务日志

## 适用场景

- 采集 agent 浏览任务中的介入模式数据集
- 训练并评估 agent 何时该求助的预测模型
- 录制带可见光标的 agent 操作演示视频

## 场景标签

`浏览器自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L12: Train agents to recognize when they're about to make mistakes by learning from patterns in successful vs. failed in
> L35: 2. **Learn patterns** - Train models to recognize pre-intervention states
> L145: 1. **Experience Encoder** - Multimodal encoder combining:

## 星数曲线

```mermaid
xychart-beta
    title "yonatantussa/chainofexperience 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-28"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 10, 10]
```

2026-12-05 10 → 2026-12-28 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e04ec823413f` · [字段定义](../../DATASET.md)*

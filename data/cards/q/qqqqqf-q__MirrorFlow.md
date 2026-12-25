# qqqqqf-q/MirrorFlow

⭐ 72 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/qqqqqf-q/MirrorFlow) · [官网](https://qqqqqf-q.github.io/MirrorFlow/) · 个人维护 · 中文 README

**聊天记录微调数字分身与模型蒸馏的训练工具链**

MirrorFlow（旧名 Qing-Digital-Self）提供从对话数据到模型训练的端到端工具链：对话数据→清洗/提取→可训练样本→微调/蒸馏→使用与评测。支持两条路线：数字分身（用聊天记录微调还原个人表达习惯）与数据蒸馏（对齐输出结构、澄清方式、拒答习惯与工具调用行为）。数字分身流程覆盖 QQ/TG 数据提取、数据清洗转换、LlamaFactory 微调与测试使用，附完整教程。部分代码参考 Weclone。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话数据到训练的闭环工具链：清洗/提取→样本→微调/蒸馏→评测
- QQ/TG 聊天数据提取与清洗转换流程
- 基于 LlamaFactory 的微调流程（Qwen2.5 1.5B Instruct + LoRA 训练示例）
- 数据蒸馏路线对齐输出结构、拒答习惯与工具调用行为

## 适用场景

- 用自己的聊天记录微调出个人风格的数字分身
- 蒸馏对齐模型的回复结构与工具调用行为
- 从 QQ/TG 导出数据构建可训练对话样本

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L24: MirrorFlow 提供一套端到端工具链：
> L26: **对话数据 -> 清洗/提取 -> 可训练样本 -> 微调/蒸馏 -> 使用与评测**。
> L50: - QQ/TG 数据提取
> L52: - LlamaFactory 微调流程

## 星数曲线

```mermaid
xychart-beta
    title "qqqqqf-q/MirrorFlow 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 70 --> 73
    line [72, 71, 72, 72]
```

2026-11-26 72 → 2026-12-25 72（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `60ab0f822f8d` · [字段定义](../../DATASET.md)*

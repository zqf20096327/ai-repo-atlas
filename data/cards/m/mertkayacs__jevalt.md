# mertkayacs/jevalt

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/mertkayacs/jevalt) · [官网](https://jevalt.mertkayacs.com) · 组织维护

**英土德三语 4B 决策模型：为给定选项输出概率**

包含三个开放权重 4B 决策模型（Deem-4B 英语、Karar-4B 土耳其语、Wähler-4B 德语）：输入情境与候选选项，经一次前向传播返回每个选项的校准概率。本仓库提供 jevalt 服务器与命令行、LoRA 训练与 GGUF 导出代码，服务器实现 Jev API（POST /v1/systemone），支持 choice/score/noul 三类问题及 abstain、coverage、reasoning 扩展。Q4_K_M GGUF 在 CPU 上约 3 GB 内存即可运行，GPU 可选；权重、训练数据与记录的决策结果发布于 Hugging Face，代码与权重均为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个单语模型按各自语言训练，choice 支持最多 62 个选项
- abstain/coverage/reasoning 可选扩展与 conformal 答案集
- Q4_K_M GGUF 约 3 GB 内存可在 CPU 运行，GPU 可选
- 训练数据、记录决策与 390 条在线测试请求公开于 Hugging Face

## 适用场景

- 客服工单按概率分派到支持团队
- 对书面政策做本地化合规判定
- 钓鱼邮件识别并隔离

## 场景标签

`微调` `推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L33: JevAlt is a set of three open-weights 4B decision models: Deem-4B for English, Karar-4B for Turkish and Wähler-4B f
> L94: - `jevalt serve` runs a GGUF build with llama.cpp or the full weights with Transformers (`--backend hf`), and `jeva

## 星数曲线

```mermaid
xychart-beta
    title "mertkayacs/jevalt 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-11-12", "2026-12-09", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 4 --> 46
    line [7, 8, 9, 10, 40, 41, 40, 41, 43]
```

2026-10-30 7 → 2026-12-28 43（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7fa4881f7dcc` · [字段定义](../../DATASET.md)*

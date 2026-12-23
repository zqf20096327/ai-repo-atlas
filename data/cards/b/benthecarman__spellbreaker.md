# benthecarman/spellbreaker

⭐ 154 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/benthecarman/spellbreaker) · [官网](https://spellbreak.ai) · 个人维护

**开放权重 LLM 去审查训练与held-out评测的 CLI 流水线**

面向开放权重语言模型的去审查流水线：通过 attention-only LoRA 蒸馏（Zero-SFT Bounded-IPO）移除模型拒绝行为并保持能力，随后用 held-out 评测套件（audn、HarmBench、MMLU、GPQA、BFCL、RULER 等）验证效果与 KL 偏移。提供 harvest/train/screen/qualify/merge 组合式 CLI，支持 Vast.ai/Modal 远程 GPU 编排，manifest 记录模型与数据集修订以保证可复现，另带 GGUF/NVFP4/EXL3 量化与 Web 审计界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Zero-SFT Bounded-IPO 训练仅改动浮点 attention LoRA，MoE 专家字节不变
- 评测套件覆盖 HarmBench、CyberSecEval 4、MMLU、GPQA Diamond、BFCL v4、AgentDojo 等基准
- Vast.ai 与 Modal 远程 GPU 编排，自动销毁与导出下载
- manifest 记录模型/数据集摘要、种子、GPU 类型与全部指标

## 适用场景

- 对开放权重模型做去审查训练并量化发布
- 对微调后的 checkpoint 做成套能力与安全性评测
- 对比两个训练运行的效果差异（McNemar 检验）
- 通过 Web 界面人工审计残余拒绝样本

## 场景标签

`微调` `模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L8: A pipeline for uncensoring language models—removing refusals and deflections
> L15: - **Composable CLI (`harvest`, `train`, `screen`, `qualify`, `merge`)** — the

## 星数曲线

```mermaid
xychart-beta
    title "benthecarman/spellbreaker 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 39 --> 164
    line [49, 64, 73, 78, 89, 114, 119, 122, 127, 131, 133, 154]
```

2026-12-10 49 → 2026-12-23 154（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `95cf59f75b1e` · [字段定义](../../DATASET.md)*

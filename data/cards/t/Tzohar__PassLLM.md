# Tzohar/PassLLM

⭐ 162 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/Tzohar/PassLLM) · 个人维护 · 中文 README

**基于 PII 与 LoRA 微调的定向密码猜测工具**

USENIX 2025 论文 PassLLM 的独立 PyTorch 实现，将 7B/4B 参数 LLM 经 LoRA 在泄露 PII 记录上微调，输入目标姓名、生日、邮箱、历史密码等信息，输出按概率排序的密码候选列表。提供 WebUI（Gradio）与 CLI 两种入口，运行时自动检测硬件后端与精度（BF16/FP16/FP32、4-bit 量化），预训练权重约 126 MB 可下载。README 声明仅供教育与安全研究用途，禁止未经授权使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LoRA 微调降低 VRAM 占用，可在消费级硬件上运行
- WebUI 与 CLI 双入口，支持 beam search 深度分级（fast/deep/superdeep）
- 提供在数百万真实泄露记录上预训练的权重文件
- Google Colab 可免本地安装直接运行

## 适用场景

- 安全研究中评估 LLM 驱动的定向密码攻击风险
- 企业评估员工密码策略的抗 PII 猜测强度
- 复现 USENIX 2025 论文实验结果

## 场景标签

`网络安全` `微调` · 领域:学习与行业

## 证据(README 行号)

> L11: **PassLLM is the world's most accurate targeted password guessing framework**, outperforming other models by 15% to
> L12: The model fine-tunes 7B/4B parameter LLMs on millions of leaked PII records using LoRA, enabling a private, high-ac
> L57: You can use the graphical interface (WebUI) or the command line to generate candidates.

## 星数曲线

```mermaid
xychart-beta
    title "Tzohar/PassLLM 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 129 --> 165
    line [132, 133, 134, 136, 137, 149, 155, 160, 161, 162]
```

2026-11-18 132 → 2026-12-17 162（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ede817c092f9` · [字段定义](../../DATASET.md)*

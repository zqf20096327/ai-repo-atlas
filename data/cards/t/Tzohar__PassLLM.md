# Tzohar/PassLLM

⭐ 172 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/Tzohar/PassLLM) · 个人维护

**面向安全测试者的定向密码猜测 LLM 工具（PassLLM 复现）**

PyTorch 实现的 PassLLM（USENIX Security 2025 论文，非官方复现）：输入目标的 PII（姓名、生日、邮箱、历史密码等），微调后的 7B/4B LLM 生成排序后的候选密码流。用 LoRA 在数百万泄露记录上训练以降低 VRAM 占用，预训练权重约 126 MB（Qwen3-4B）。提供 WebUI（Gradio）与 CLI 两种入口，beam search 深度分五档可调。声明仅用于教育与安全研究，需获授权方可使用。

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

- LoRA 微调 Qwen3 4B 模型，权重约 126 MB
- WebUI（Gradio）与 CLI 双入口，流式输出排序候选
- 硬件自动检测，支持 NVIDIA/AMD GPU、CPU 与 Mac M1/M2
- <10GB NVIDIA GPU 自动启用 4-bit 量化

## 适用场景

- 渗透测试/红队授权评估中测试密码强度
- Active Directory 审计与 DFIR 场景
- 研究 LLM 基于密码攻击以改进防御机制

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: # PassLLM: AI-Based Targeted Password Guessing
> L12: **PassLLM is the world's most accurate targeted password guessing framework**, outperforming other models by 15% to
> L31: * **Password Guessing:** Runs on **Any GPU**, Nvidia or AMD. A standard CPU or Mac (M1/M2) is also sufficient to ru

## 星数曲线

```mermaid
xychart-beta
    title "Tzohar/PassLLM 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 130 --> 175
    line [133, 134, 136, 137, 149, 155, 160, 161, 162, 163, 166, 168, 167, 170, 172, 172]
```

2026-11-26 133 → 2026-12-25 172（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `235f4a63b89c` · [字段定义](../../DATASET.md)*

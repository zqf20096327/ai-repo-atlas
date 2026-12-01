# l8cv/BusterX

⭐ 54 · Python · BSD-3-Clause · 推送 2026-11-13 · [GitHub](https://github.com/l8cv/BusterX) · 个人维护

**面向研究者的 MLLM 生成内容检测与解释方法及数据集**

BusterX 系列是基于多模态大模型的 AI 生成内容检测方法，覆盖视频伪造检测（BusterX）与跨模态图像+视频检测与解释（BusterX++），随附 GenBuster 系列训练数据与评测基准。仓库提供 uv 环境管理安装、make 命令下载构建 Hugging Face 数据集、评测与训练脚本（DAPO/GSPO），基于 ms-swift 构建。默认配置面向 8×H100 80GB，数据集为需申请访问的 gated 资源，BSD 3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MLLM 实现视频伪造与跨模态 AIGC 的检测并输出解释
- 提供 GenBuster-200K 等训练数据与两个评测基准
- 支持 DAPO 与 GSPO 两种训练方式及自定义基准评测
- 2026/06 修订版基座模型更新为 Qwen3.5

## 适用场景

- 复现论文中对 AI 生成视频/图像的检测评测
- 在自己的多模态检测任务上微调训练
- 使用 GenBuster-Bench 做跨模态生成内容检测基准测试

## 场景标签

`模型评测` `多模态` `微调` · 领域:评测与运维

## 证据(README 行号)

> L14: BusterX is a family of MLLM-based methods for detecting and explaining AI-generated content. The project includes:
> L17: - **BusterX**: MLLM-Powered AI-Generated Video Forgery Detection and Explanation
> L52: > Default settings target 8×H100 80GB. Adjust hyperparameters as needed.

## 星数曲线

```mermaid
xychart-beta
    title "l8cv/BusterX 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-20", "2026-12-01"]
    y-axis "stars" 50 --> 55
    line [51, 52, 51, 52, 53, 54, 54]
```

2026-10-29 51 → 2026-12-01 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bcf99b97be24` · [字段定义](../../DATASET.md)*

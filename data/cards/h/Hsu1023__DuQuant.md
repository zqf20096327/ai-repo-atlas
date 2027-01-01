# Hsu1023/DuQuant

⭐ 192 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hsu1023/DuQuant) · [官网](https://arxiv.org/abs/2406.01721) · 个人维护

**LLM 4-bit 权重-激活量化的研究工具：双重变换消除离群值**

NeurIPS 2024 Oral 论文 DuQuant 的官方代码库，用旋转变换与置换变换消除 LLM 中的大量与普通离群值，实现 W4A4（含 KV4）后训练量化。提供预处理、量化（RTN/GPTQ/LWC）与评测流程，并实现 Ada/ Ampere/Hopper 三个 INT4 CUDA 推理后端；另有 video-quantization 分支支持 MiniMax H3 与 Wan2.2 视频生成模型量化。安装需 conda 环境与 git clone 源码，打包解码需独立 Triton>=3.3.0 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 旋转+置换双重变换消除 down_proj 层大量离群值，支持 W4A4KV4
- Ada（RTX 4090）、Ampere（A100/A40）、Hopper（GH200）三个 INT4 CUDA 推理后端自动选择
- video-quantization 分支支持 MiniMax H3 与 Wan2.2-T2V-A14B 视频量化
- 用 nanolize 重构代码库，保留 58 个 CLI 选项与 272 个公开接口名

## 适用场景

- 对 LLaMA/Qwen 等模型做 4-bit 权重-激活量化并评测 PPL 与零样本任务
- 在 A100/A40/RTX 4090/GH200 上运行打包 INT4 推理
- 对视频生成模型（Wan2.2/MiniMax H3）做 W4A4 量化

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Welcome to the official code repository for "DuQuant: Distributing Outliers via Dual Transformation Makes Stronger Q
> L28: - DuQuant proposes to use **Rotation transformation** and **Permutation transformation** to effectively eliminate b
> L49: We implement an Ada (SM89) CUDA backend for DuQuant, including calibrated dual rotations and permutations, packed I

## 星数曲线

```mermaid
xychart-beta
    title "Hsu1023/DuQuant 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-19", "2027-01-01"]
    y-axis "stars" 189 --> 193
    line [190, 191, 192, 192]
```

2026-12-03 190 → 2027-01-01 192（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f2ab4dfe5d7d` · [字段定义](../../DATASET.md)*

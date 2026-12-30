# EvolvingLMMs-Lab/LLaVA-OneVision-2.5

⭐ 1,361 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2.5) · 组织维护 · 中文 README

**开源多模态模型全家桶：开放数据、代码与权重的视频/图像理解训练框架**

LLaVA-OneVision 系列的 2.5 版本发布仓库：提供 4B/9B 等多个模型权重、训练数据集、视觉编码器与基于 Megatron 的训练脚本，可复现完整训练流程。模型支持单图、多图与视频输入，2.5 版引入码流级视觉 token 化（APC）、流式边看边答的 fork-and-commit 双工推理，以及离线与流式样本的联合训练配方；训练以 Docker 环境加单节点 8 GPU 脚本提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4B/9B 模型支持最高 30 fps 流式视频并自主决定何时应答
- APC 从视频码流提取运动向量/残差用于时间预算分配
- 开放 6 个数据集发布，含 180,497 长视频的时戳描述数据
- 提供 Docker 训练环境与 1/8 GPU 的 SFT、64K 序列、冒烟测试脚本

## 适用场景

- 复现或微调一个开源多模态视频理解模型
- 搭建长视频/直播流式问答应用
- 基于公开训练数据研究多模态训练配方

## 场景标签

`多模态` `模型训练` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: **A unified multimodal model with open data, code, and weights**
> L23: **LLaVA-OneVision-2.5** supports single images, multiple images, and video. The 4B and 9B models process live video
> L136: Build the image from the repository root. The Dockerfile uses NVIDIA PyTorch 25.04 with `flash-linear-attention==0

## 星数曲线

```mermaid
xychart-beta
    title "EvolvingLMMs-Lab/LLaVA-OneVision-2.5 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 1248 --> 1371
    line [1258, 1259, 1260, 1261, 1262, 1263, 1266, 1270, 1274, 1277, 1278, 1279, 1281, 1294, 1304, 1319, 1334, 1338, 1361]
```

2026-12-01 1,258 → 2026-12-30 1,361（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3a81760831e3` · [字段定义](../../DATASET.md)*

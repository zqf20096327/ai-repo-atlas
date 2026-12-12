# CodeGeek04/neuralzip

⭐ 3 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/CodeGeek04/neuralzip) · [官网](https://neuralzip-web.vercel.app) · 个人维护

**用文件自身训练的小模型做无损文本压缩的 Python 工具**

对单个文本文件训练一个小型 transformer，将学习到的权重与算术编码流一起写入 .nzip 归档，解码时用保存的模型逐字节重建并通过 SHA-256 校验。提供 encode/decode 两条 CLI 命令与 Python API，另附基于 Next.js 的本地浏览器 playground（TensorFlow.js 训练，文件不离开设备）。默认 CPU 单线程训练 60 秒，可选用 MPS/CUDA 加速；限制包括 Python 输入 16 MiB、小文件因模型开销可能变大，且无传统压缩回退路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 训练+算术编码的单一路径，归档携带模型权重、流、设置与 SHA-256
- 默认 CPU 单线程训练，可用 --device mps/cuda 选配 GPU 加速
- 浏览器 playground 本地运行，无需账号、API key 或处理服务器
- 保留 BOM、Unicode、CRLF 等任意字节，解码前做重建校验

## 适用场景

- 对文本文件做带完整性校验的无损压缩归档
- 本地体验按文件训练的神经压缩，不上传数据
- 研究神经预测+算术编码的可复现实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Lossless text compression with a model trained on your file.**
> L5: Neuralzip trains a small transformer, stores its weights with an arithmetic-coded stream, and restores every origina

## 星数曲线

```mermaid
xychart-beta
    title "CodeGeek04/neuralzip 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `10f2c0a5df9d` · [字段定义](../../DATASET.md)*

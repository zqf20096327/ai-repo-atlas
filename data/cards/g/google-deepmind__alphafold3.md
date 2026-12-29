# google-deepmind/alphafold3

⭐ 8,925 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/google-deepmind/alphafold3) · 组织维护

**给结构生物学研究者：预测蛋白质及生物分子相互作用的推断管线**

AlphaFold 3 推断管线的官方实现：输入 JSON 描述的序列（蛋白质/配体等），经数据管线（基因与模板搜索，仅 CPU）与模型推断（需 GPU）输出生物分子复合物结构预测。模型参数需单独从 Google 下载并受其使用条款约束；另提供 SynthID Bio-structure 水印版与 Leaving Atom 微调版参数。通过 Docker 运行，源码 Apache 2.0，参数条款独立；声明不用于临床用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推断管线分 CPU 数据管线与 GPU 推断两部分，可用 flag 分开运行
- 模型参数需从 Google 下载，受单独使用条款约束
- 提供 SynthID 水印版与 Leaving Atom 微调版两组替代参数
- 镜像并部分内置 BFD/PDB/UniProt 等参考数据库

## 适用场景

- 本地运行蛋白质及分子复合物结构预测
- 复现论文中的 AlphaFold 3 推断结果
- 生成带 SynthID 水印的结构用于来源识别研究

## 场景标签

 · 领域:计算生物学/结构预测

## 证据(README 行号)

> L5: This package provides an implementation of the inference pipeline of
> L32: This repository contains all necessary code for AlphaFold 3 inference. You can
> L81: * `--run_inference` (defaults to `true`): whether to run the inference. This

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/alphafold3 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 8807 --> 8935
    line [8817, 8822, 8826, 8832, 8840, 8843, 8848, 8854, 8862, 8864, 8866, 8867, 8871, 8873, 8876, 8882, 8888, 8892, 8896, 8901, 8905, 8910, 8915, 8917, 8920, 8925, 8925]
```

2026-11-30 8,817 → 2026-12-29 8,925（+108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `756d0b9c213f` · [字段定义](../../DATASET.md)*

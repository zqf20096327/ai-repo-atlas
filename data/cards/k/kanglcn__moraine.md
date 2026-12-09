# kanglcn/moraine

⭐ 45 · Python · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/kanglcn/moraine) · [官网](https://kanglcn.github.io/moraine/) · 个人维护 · 中文 README

**给 InSAR 研究者的大数据相位后处理工具链**

从配准 SAR 影像（GAMMA 结果）计算形变时间序列：选择 PS/DS、相位链接、深度学习滤波、相位解缠并计算视线位移。以函数集合而非固定流程提供，数据为 numpy/cupy 数组与 zarr 磁盘数组，分块处理超内存数据，支持 CPU 与 GPU。处理链为 TOML 流水线文件，重跑时跳过未变更步骤。命令行自文档化并输出 JSON，供脚本与编码代理驱动。面向熟悉 InSAR 的科研用户；处于 alpha 阶段，API 可能在版本间变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- PS/DS 选择与 EMI 相位链接、EMCF 相位解缠
- Noise2Fringe 及其 Transformer 深度学习滤波，PyTorch 运行
- zarr 分块处理超内存数据，支持 CPU 与多 GPU（numba.cuda）
- AGENTS.md 支持编码代理驱动处理链并核验结果

## 适用场景

- Sentinel-1 影像堆栈的形变时间序列计算
- 超内存规模 SAR 数据的 GPU 分块处理
- 用 AI 编码代理代为运行并核验 InSAR 流水线
- 按科研需求自行组合 PS/DS/解缠步骤

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L31: moraine takes co-registered SAR images (GAMMA results) to deformation time series: it selects persistent and
> L33: displacements. It is a collection of functions rather than a fixed workflow, made for data larger than memory and f
> L56: - 🤖 **Agent ready**: AGENTS.md tells coding agents how to

## 星数曲线

```mermaid
xychart-beta
    title "kanglcn/moraine 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-12-07", "2026-12-09"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-10 44 → 2026-12-09 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `b9f15b6121e2` · [字段定义](../../DATASET.md)*

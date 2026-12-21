# kanglcn/moraine

⭐ 45 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/kanglcn/moraine) · [官网](https://kanglcn.github.io/moraine/) · 个人维护 · 中文 README

**面向 InSAR 研究者的大数据雷达干涉后处理管线库**

将配准后的 SAR 图像（GAMMA 或 ISCE2 结果）处理为形变时间序列：选取 PS/DS 点、相位连接、深度学习滤波、相位解缠并计算视线向位移。设计为函数集合而非固定工作流，基于 numpy/cupy 数组与 zarr 分块处理超内存数据，支持 CPU 与 GPU。提供 10 条经样本数据端到端验证的示例管线、TOML 可断点重跑的管线文件，以及人类、脚本和 AI agent 均可调用的自文档化命令行。处于 alpha 开发阶段，API 可能在版本间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- PS/DS 选取、EMI 相位连接、EMCF 解缠与闭合相位校正
- Noise2Fringe 及其 Transformer 深度学习滤波（PyTorch 运行预训练模型）
- zarr 分块处理超内存数据，numba/numba.cuda 支持 CPU 与多 GPU
- AGENTS.md 与 --json 输出支持 AI agent 驱动处理管线

## 适用场景

- 将 GAMMA/ISCE2 的 SAR 堆栈处理为毫米级形变时间序列
- 在没有固定工作流满足的复杂形变场景下自组处理链
- 让编码 agent 按 AGENTS.md 运行并核验 InSAR 管线
- 导出 GeoPackage 在 QGIS 中查看点位形变

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L32: moraine takes co-registered SAR images (GAMMA or ISCE2 results) to deformation time series: it selects persistent a
> L45:  unwrapping errors corrected by phase closure; moraine's own code, no GAMMA needed.
> L49: - ⚡ **CPU and GPU**: numba kernels on the CPU cores, numba.cuda kernels on one or several GPUs; most API functions 

## 星数曲线

```mermaid
xychart-beta
    title "kanglcn/moraine 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-21"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-22 44 → 2026-12-21 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c33c4404852f` · [字段定义](../../DATASET.md)*

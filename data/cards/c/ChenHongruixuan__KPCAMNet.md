# ChenHongruixuan/KPCAMNet

⭐ 77 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/ChenHongruixuan/KPCAMNet) · 组织维护

**遥感影像无监督变化检测工具包：无需标签在 CPU 上检出变化**

基于 IEEE TCYB 2022 论文的 Python 包，从两幅 VHR 影像自身学习卷积核（KPCA）实现无监督变化检测，支持二类与多类变化区分。统一命令行接口内置 14 种对比方法（CVA、MAD、SFA、SAE 等）与 3 个武汉数据集，每方法在 CPU 上处理 1000×1000 像素影像不到半分钟，且声明无需 GPU、无需 GDAL 与 PyTorch。支持自定义影像（GeoTIFF/PNG/JPEG/NPY）、Python API、参数调优、基准测试及自行添加方法或数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- KPCA 从双时相影像自身学习卷积核，无需标注训练数据
- 统一接口内置 15 种方法与 3 个 VHR 数据集（约 19 MB）
- CPU 运行，README 声明无需 GPU、GDAL 与 PyTorch
- 支持自定义方法/数据集扩展与 benchmark 命令

## 适用场景

- 对配准后的双时相遥感影像做无监督变化检测
- 在无 GPU 环境下批量复现 15 种变化检测方法的基准结果
- 将 KPCA 卷积层作为特征提取器用于其他任务
- 为自有影像数据建立变化检测流程并输出 GeoTIFF 变化图

## 场景标签

 · 领域:遥感/地球观测

## 证据(README 行号)

> L16: * **Finds changes without any labels**: KPCA-MNet learns its convolution kernels from the two images themselves, wi
> L62: Tested on Linux with Python 3.12. GDAL and PyTorch are not needed.
> L67: python -m kpcamnet run <method> <dataset>

## 星数曲线

```mermaid
xychart-beta
    title "ChenHongruixuan/KPCAMNet 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-12-31 77 → 2027-01-02 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `24c14cec1659` · [字段定义](../../DATASET.md)*

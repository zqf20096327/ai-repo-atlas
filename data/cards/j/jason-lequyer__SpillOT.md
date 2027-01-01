# jason-lequyer/SpillOT

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/jason-lequyer/SpillOT) · [官网](https://jason-lequyer.github.io/SpillOT/) · 个人维护

**给高维复用成像研究者去除通道串扰与噪声的工具包**

面向高维复用成像（如 IMC、Opal/Vectra）的串扰去除与去噪工具包，提供 Fiji 插件、QuPath 扩展和独立命令行三种使用方式。核心机制：用户指定疑似串入目标通道的来源通道，工具仅在结构 patch 相似性检测到局部匹配处移除信号，而非全局线性扣除；另含基于 PyTorch 的自监督去噪器，可在 GPU 上运行，也支持 2D 图像去噪。输出为保留原数据类型的 OME-TIFF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用户指定串扰来源，仅在结构 patch 相似性匹配处移除信号
- 提供 Fiji 插件、QuPath 扩展与独立命令行三种运行方式
- 手动串扰矩阵 CSV 记录目标/来源通道对应关系，可由插件菜单自动生成
- 可选 GPU 加速（Metal / CUDA），去噪器基于 PyTorch

## 适用场景

- 清除多重免疫组化图像堆栈中的通道渗漏信号
- 对含高斯/泊松噪声的显微图像做去噪
- 在工作站或计算集群上按通道批量处理 TIFF 堆栈
- 从 Opal/Vectra 数据导出的多通道图像做预处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Highly multiplexed imaging techniques are widely used to study tissue architecture, cell states, and cell-cell inter
> L7: Unlike ordinary linear compensation, SpillOT does not simply subtract one channel globally from another. Instead, th
> L265: The denoiser is not part of the Fiji plugin, but you can run it from the command line. We first need to install py

## 星数曲线

```mermaid
xychart-beta
    title "jason-lequyer/SpillOT 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-17", "2026-12-18", "2027-01-01"]
    y-axis "stars" 11 --> 16
    line [13, 12, 13, 15, 15]
```

2026-12-02 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b618d32f3cca` · [字段定义](../../DATASET.md)*

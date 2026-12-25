# uncbiag/OAI_analysis_2

⭐ 33 · Jupyter Notebook · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/uncbiag/OAI_analysis_2) · 组织维护

**科研工具：对 OAI 膝关节 MRI 自动分割软骨并测量厚度**

面向骨关节炎倡议（OAI）MRI 数据的开源分析工具包：以 3D U-Net 分段股骨与胫骨软骨，用 uniGradICON 配准至膝关节图谱空间，构建软骨网格并做最近点厚度估计，再展开为 2D 厚度图谱。提供 CLI（oai-analysis）与 Python API（OAPipeline），支持 YAML 配置替换各阶段、插件注册、批量项目管理（断点续跑、逐病例日志与质检标记）。PyPI 安装，需 Python 3.11+；GPU 需先装 CUDA 版 PyTorch，无 CUDA 时部分测试跳过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3D U-Net 软骨分割与 uniGradICON 深度配准
- 软骨厚度测量并展开为 2D 图谱厚度图
- project 批量管理：断点续跑、并行调度、provenance 记录与 Needs Review/Failed 质检标记
- 各阶段可通过 YAML 配置或插件机制替换

## 适用场景

- 批量处理 OAI 膝关节 MRI 并提取软骨厚度生物标志物
- 对单例 DICOM 序列运行完整分割-配准-测量流程
- 科研复现中替换分割或配准阶段做对比实验

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L22: This repository contains open-source analysis approaches for the Osteoarthritis Initiative (OAI) magnetic resonance
> L30: 1. **Deep Learning Segmentation**: Automatic cartilage segmentation (femoral and tibial cartilage) using a 3D UNet.
> L31: 2. **Deep Learning Atlas registration**: Registration of the cartilage meshes with associated cartilage thickness t

## 星数曲线

```mermaid
xychart-beta
    title "uncbiag/OAI_analysis_2 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-12", "2026-12-25"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-26 31 → 2026-12-25 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fd8bf903eaa4` · [字段定义](../../DATASET.md)*

# DCBIA-OrthoLab/SlicerAutomatedDentalTools

⭐ 190 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/DCBIA-OrthoLab/SlicerAutomatedDentalTools) · 组织维护

**3D Slicer 牙颌影像自动分割与标志点识别扩展**

基于 3D Slicer 的扩展，提供 AMASSS（CBCT 自动分割）、ALI（CBCT/IOS 标志点识别）、ASO 自动摆位、AReg 配准等模块的图形界面，底层使用机器学习模型，模型需通过界面按钮手动下载；兼容 Slicer 5.6.1 稳定版与 5.7.0 nightly。另含批量裁剪、匿名化、MRI2CBCT、面部不对称分类等模块，以及一个调用本地 LLM 的 Agent 模块，可从自然语言请求路由并运行其他模块。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AMASSS/ALI 提供图形界面，无需编程即可运行分割与标志点预测
- 模块覆盖 CBCT 与 IOS 两类输入，支持单文件或批量文件夹处理
- Agent 模块使用本地 LLM 从自然语言请求调度其他模块
- 新模型可由用户自行添加选择

## 适用场景

- 对 CBCT 影像批量做颅颌面结构分割
- 在正畸/颅面分析流程中自动识别标志点
- 对牙列扫描自动标准化摆位与配准
- 医疗文档批量匿名化

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: Slicer automated dental tools is an extension that allows users to perform automatic **segmentation**, **landmark i
> L39: |Agent|AI assistant that runs the other modules from a natural-language request, using a local LLM.|

## 星数曲线

```mermaid
xychart-beta
    title "DCBIA-OrthoLab/SlicerAutomatedDentalTools 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07"]
    y-axis "stars" 181 --> 191
    line [182, 184, 185, 186, 188, 189, 188, 189, 190, 190]
```

2026-11-07 182 → 2026-12-07 190（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e0ff67da56ba` · [字段定义](../../DATASET.md)*

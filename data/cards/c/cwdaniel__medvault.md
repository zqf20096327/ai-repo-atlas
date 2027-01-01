# cwdaniel/medvault

⭐ 54 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/cwdaniel/medvault) · 个人维护

**本地隐私医学影像工作站：读取 CT/MRI/X 光光盘并生成 AI 标注与通俗摘要**

面向个人用户运行在本地 PC 的 DICOM 影像工作站：将影像光盘或任意 DICOM 文件夹导入统一仪表盘，在浏览器中提供 2D/3D 查看器（CT/MRI/X 光/透视序列）。AI 部分：通过 Ollama 运行 MedGemma 逐序列读取图像并生成通俗语言摘要；TotalSegmentator 对 CT 做约 117 个器官/骨骼/血管的分割、体积测量与左右不对称检查；SynthSeg 对脑 MRI 做详细脑结构分割。仪表盘仅监听 127.0.0.1，数据不出本机。README 明确声明 AI 输出来自研究模型、可能有遗漏和编造，放射科医生报告才是参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Ollama 本地运行 MedGemma 生成逐研究通俗摘要与逐图 AI 笔记
- TotalSegmentator 做 CT 器官分割、体积测量与不对称检查并叠加彩色器官图层
- SynthSeg（FreeSurfer 8.2）对脑 MRI 分割脑叶与深部结构并给出体积
- 自然语言 Assistant 操作查看器，数值来自测量工具而非模型记忆

## 适用场景

- 把影像光盘的 CT/MRI 导入本机统一查看，免去各光盘自带查看器
- 在医生报告旁对照影像，定位报告提到的病灶并就当前图像提问
- 本地运行器官/脑结构分割获得体积数据
- 用通俗语言摘要帮助准备向医生提出的问题

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: - **MedGemma** (through Ollama) reads representative images from every series
> L11: - **TotalSegmentator** maps ~117 organs, bones and vessels on CT, measures their
> L17: Nothing leaves your PC. The dashboard only listens on `127.0.0.1`.

## 星数曲线

```mermaid
xychart-beta
    title "cwdaniel/medvault 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 32 --> 56
    line [34, 35, 36, 38, 54, 54]
```

2026-12-10 34 → 2027-01-01 54（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `dcbeafa48b3a` · [字段定义](../../DATASET.md)*

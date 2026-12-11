# ayushcmd/cargo-vision-ai

⭐ 39 · Python · Apache-2.0 · 推送 2026-11-21 · [GitHub](https://github.com/ayushcmd/cargo-vision-ai) · 个人维护

**铁路货车视频的本地视觉检测平台：识别车号与缺陷**

本地运行的铁路货车巡检软件：读取轨道旁摄像头视频，级联执行 YOLOv8 货车定位与计数、11 位车号模板定位与 EasyOCR 识别（含 Modulo-10 校验）、Zero-DCE/NAFNet 低照度与去模糊增强、结构缺陷检测，并将结果写入 SQLite、生成 PDF 合规报告。面向铁路场站巡检与研究者提供技术原型，README 明确声明非认证安全联锁系统，调度决策仍由认证机构负责。前后端分别为 FastAPI 与 React。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- YOLOv8 级联管线：货车检测计数、车号模板定位、缺陷检测
- EasyOCR 识别 11 位车号并做 Modulo-10 校验与字段解码
- Zero-DCE/NAFNet/SCI 低照度增强与运动去模糊
- 8 个模型权重随仓库提供（共 147.78 MB），含示例视频

## 适用场景

- 自动化轨道旁货车车号识别与清点
- 检测破损弹簧、开盖、开舱门等结构异常并关联车号
- 生成带截图与校验徽章的多页 PDF 检查报告

## 场景标签

`目标检测` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L40: **CargoVision AI** is a specialized computer-vision inspection engine designed to automate trackside rolling stock 
> L97: - **Automated Rolling Stock Detection & Counting:** Custom-trained YOLOv8 models localize wagons as they enter the 

## 星数曲线

```mermaid
xychart-beta
    title "ayushcmd/cargo-vision-ai 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-12-03", "2026-12-11"]
    y-axis "stars" 38 --> 42
    line [39, 41, 40, 41, 40, 39, 39]
```

2026-11-16 39 → 2026-12-11 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b3434de87b1c` · [字段定义](../../DATASET.md)*

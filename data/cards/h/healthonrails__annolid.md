# healthonrails/annolid

⭐ 65 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/healthonrails/annolid) · 组织维护

**多动物行为标注、分割跟踪与行为量化分析平台**

Annolid 将桌面标注 GUI、CLI 工作流、多动物分割与姿态跟踪、行为/行为谱（ethogram）量化报告、离线 3D 动物数字孪生整合在同一可复现工作区中。用户从单帧标注出发，用 Cutie/SAM3/YOLO 等后端传播掩码与关键点，提供 Track QC、身份修复工具，并可导出 HTML5/SVG/Excel 报告与 NWB 格式。默认安装精简 GUI，重型运行时按需下载；许可证为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单帧种子标注传播生成多动物掩码与 14 关键点轨迹
- 支持 GroundingDINO/SAM、Florence-2 等文本提示生成形状
- 内置 Three.js + MuJoCo 的 Mouse/Rat/FlyBody 3D 数字孪生
- 兼容导入导出 DeepLabCut、SLEAP、NWB (ndx-pose) 等格式

## 适用场景

- 标注并跟踪家中笼养小鼠多只个体的行为视频
- 计算行为谱时间预算、个体间距离与空间区域轨迹
- 在 Google Colab 上远程训练姿态检测模型
- 生成可直接发布的 HTML5/SVG 行为分析报告

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: Annolid combines a fast desktop annotation GUI (`annolid`), a composable CLI (`annolid-run`), multi-animal segmenta
> L41: |**Track multiple animals & audit IDs**|Propagate seed frames with **Cutie**, **SAM3**, or **YOLO/YOLOE**; isolate 
> L44: |**Score behavior & publish reports**|Code BORIS-compatible ethograms with **Timeline** and **Flags**, discover uns

## 星数曲线

```mermaid
xychart-beta
    title "healthonrails/annolid 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-13", "2026-12-22", "2026-12-23", "2027-01-02"]
    y-axis "stars" 59 --> 66
    line [60, 62, 63, 64, 65, 65]
```

2026-12-03 60 → 2027-01-02 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `8354edf78e09` · [字段定义](../../DATASET.md)*

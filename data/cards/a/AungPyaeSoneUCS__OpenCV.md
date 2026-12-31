# AungPyaeSoneUCS/OpenCV

⭐ 6 · Python · 推送 2026-12-11 · [GitHub](https://github.com/AungPyaeSoneUCS/OpenCV) · [官网](https://github.com/AungPyaeSoneUCS/OpenCV) · 个人维护

**缅甸历史手稿图像修复与文字分割的 CV 项目**

一个可复现的计算机视觉项目，面向退化的缅甸历史手写（贝叶经风格）页面：先生成带精确 ground truth 的合成基准，再依次执行光照校正、损伤修补、去偏斜、自适应二值化四个可独立开关的修复阶段，随后进行行、三区几何、字符组件、叠字与音节簇分割，并用 PSNR/SSIM/IoU/F1 等指标评分，含三变体消融实验。参数集中在 YAML，随机种子固定保证可复现；提供五标签 Streamlit 交互界面与 66 个测试。需 Python 3.10+，缅甸 TrueType 字体需自行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合成基准生成带精确 ground truth，种子固定可精确复现
- 四个可独立开关的修复阶段：光照校正、损伤修补、去偏斜、二值化
- 缅甸文感知分割：三区几何、叠字拆分、音节簇分组
- PSNR/SSIM/DRD/IoU/F1 形式化评估与三变体消融

## 适用场景

- 修复与分割退化的缅甸历史手稿扫描页
- 为低资源文字的 OCR/分割研究构建带 ground truth 的合成数据集
- 论文答辩时用 Streamlit 应用逐阶段展示流水线结果

## 场景标签

`图像视频处理` `OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: A reproducible Master's-level computer-vision project for restoring degraded Myanmar
> L10: 2. restore the page (illumination, damage inpainting, deskew, binarisation),
> L12: 4. score restoration and segmentation with formal metrics,

## 星数曲线

```mermaid
xychart-beta
    title "AungPyaeSoneUCS/OpenCV 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 6, 6]
```

2026-12-24 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7ea4c819d3d1` · [字段定义](../../DATASET.md)*

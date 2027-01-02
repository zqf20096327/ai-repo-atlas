# esimov/caire

⭐ 10,932 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/esimov/caire) · 个人维护

**开发者用的内容感知图片缩放库，基于 seam carving 算法**

基于 Seam Carving 论文的 Go 图像缩放库：从图像生成能量图（边缘检测），用动态规划寻找并移除能量最低的接缝，实现图像的缩小或放大，支持水平与垂直两个方向的缩放。内置 Pigo 轻量人脸检测与文本检测，避免缩放时人脸和文字区域变形；支持保护/移除掩码、多格式输出、stdin/stdout 管道、目录递归并发处理与 GUI 预览。CLI 工具形式，需 Go 环境或经 Homebrew 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- seam carving 内容感知缩放，支持缩小与放大、横竖双向
- 内置人脸检测（Pigo）与文本检测避免变形
- 保护/移除二值掩码控制可改动区域
- stdin/stdout 管道与目录并发处理，多格式输出

## 适用场景

- 批量缩放图片时保护人脸和文字区域不被拉伸
- 把图片改为正方形或按百分比缩小尺寸
- 在命令行管道中把图片缩放嵌入工作流

## 场景标签

`人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: **Caire** is a content aware image resize library based on *Seam Carving for Content-Aware Image Resizing* paper.
> L13: * An energy map (edge detection) is generated from the provided image.
> L100: The library is capable to detect human faces prior resizing the images by using the lightweight Pigo (https://gith

## 星数曲线

```mermaid
xychart-beta
    title "esimov/caire 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10927 --> 10939
    line [10928, 10930, 10932, 10933, 10934, 10935, 10937, 10938, 10937, 10938, 10937, 10936, 10934, 10935, 10936, 10935, 10933, 10933]
```

2026-12-03 10,928 → 2027-01-02 10,933（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `faf306931057` · [字段定义](../../DATASET.md)*

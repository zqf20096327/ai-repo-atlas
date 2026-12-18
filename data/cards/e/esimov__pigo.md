# esimov/pigo

⭐ 4,751 · Go · MIT · 推送 2026-12-17 · [GitHub](https://github.com/esimov/pigo) · 个人维护

**Go 原生人脸/五官/目标检测计算机视觉库**

基于 Pixel Intensity Comparison 论文实现的 Go 原生视觉库，提供人脸检测、瞳孔/眼睛定位（v1.2.0 起）、面部特征点检测（v1.3.0 起）与 ORB 目标识别（v1.6.0 起）。级联文件直接嵌入生成的二进制，安装时无需额外第三方模块或图像预处理。通过 go install 安装，提供内置 CLI（支持 stdin/stdout 管道与 JSON 输出）、WASM 版本、发布页预编译二进制及 snapcraft 包，并可将库编译为共享对象供 Python 等语言嵌入。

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

- 级联文件直接嵌入二进制，无需安装 OpenCV 或第三方模块
- 支持瞳孔/眼睛定位与面部特征点检测
- WASM 支持，实时人脸检测约 60 FPS
- 基于 ORB 的目标识别能力（v1.6.0 起）

## 适用场景

- 在照片或摄像头画面中检测人脸并定位瞳孔与面部特征点
- 以 CLI 管道方式对图片批量检测并输出 JSON 坐标
- 在浏览器中通过 WASM 运行实时人脸检测
- 嵌入 Python 程序作为共享库进行人脸检测

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: Pigo is a **native computer vision library** featuring face detection, pupil/eyes localization, facial landmark poin
> L11: Starting from **v1.6.0** the library has been enhanced with **object recognition** capabilities, using ORB as base 
> L42: - [x] **Webassembly support**

## 星数曲线

```mermaid
xychart-beta
    title "esimov/pigo 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 4743 --> 4753
    line [4744, 4747, 4746, 4748, 4749, 4751, 4752, 4750, 4751, 4751]
```

2026-11-19 4,744 → 2026-12-18 4,751（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a0d2e8844d7b` · [字段定义](../../DATASET.md)*

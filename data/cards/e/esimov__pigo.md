# esimov/pigo

⭐ 4,755 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/esimov/pigo) · 个人维护

**Go 原生视觉库：人脸/瞳孔/关键点检测与目标识别**

以 Go 实现的计算机视觉库，提供人脸检测、瞳孔/眼睛定位、面部关键点检测与基于 ORB 的目标识别。人脸检测基于 Pixel Intensity Comparison 论文实现，不依赖 OpenCV 或 cgo 绑定，级联文件嵌入生成的二进制文件。支持编译为 WASM 在浏览器中运行实时检测，可经 cgo 编译为共享对象嵌入 Python 等语言，提供 CLI 工具与实时摄像头演示。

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

- 无需 OpenCV 或第三方模块，级联文件嵌入二进制
- 支持人脸检测、瞳孔定位、面部关键点与 ORB 目标识别
- 支持 WASM 编译，浏览器实时检测演示
- 提供 CLI 工具与 stdin/stdout 管道、JSON 输出

## 适用场景

- 在 Go 项目中做人脸与面部关键点检测
- 浏览器端实时人脸检测（WASM）
- 通过共享对象在 Python 程序中调用检测能力
- 命令行批量处理图片检测并输出 JSON 坐标

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L9: Pigo is a **native computer vision library** featuring object recognition, face detection, pupil/eyes localization a
> L31: - [x] Does not require OpenCV or any 3rd party modules to be installed
> L40: - [x] **Webassembly support**

## 星数曲线

```mermaid
xychart-beta
    title "esimov/pigo 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4745 --> 4756
    line [4747, 4746, 4748, 4749, 4751, 4752, 4750, 4751, 4753, 4755, 4755]
```

2026-11-27 4,747 → 2026-12-26 4,755（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2824ece3c284` · [字段定义](../../DATASET.md)*

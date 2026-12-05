# bitscoper/Bitscoper_Visionscope

⭐ 10 · Python · GPL-3.0 · 推送 2026-10-12 · [GitHub](https://github.com/bitscoper/Bitscoper_Visionscope) · 个人维护

**基于 Ultralytics YOLO26 的 Streamlit 视觉检测应用**

一个 Streamlit 应用，使用 Ultralytics YOLO26 模型对图片文件、视频文件、网络摄像头和 RTSP 流执行目标检测、旋转框（OBB）检测、实例分割和姿态估计，四种任务各有截图演示。README 提供基于 python3.12 venv 的源码运行方式，运行命令为 streamlit run main.py，并附 NixOS 下 libstdc++ 报错的解决方法。作者声明开发过程不使用 AI 生成代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持目标检测、OBB 检测、分割、姿态估计四种任务
- 输入源覆盖图片/视频文件、摄像头与 RTSP 流
- 基于 Ultralytics YOLO26 模型实现
- 提供 NixOS 下的运行问题解决方案

## 适用场景

- 对本地图片或视频跑目标检测与分割
- 接入摄像头或 RTSP 流做实时检测
- 需要旋转框检测或姿态估计时用界面快速推理

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Object Detection, Oriented Bounding Boxes (OBB) Object Detection, Object Segmentation, and Pose Detection from Image
> L42: - I only use AI to search for alternatives and possibilities during brainstorming. AI-generated code from contribut

## 星数曲线

```mermaid
xychart-beta
    title "bitscoper/Bitscoper_Visionscope 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-05"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-02 10 → 2026-12-05 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `361b548a15c0` · [字段定义](../../DATASET.md)*

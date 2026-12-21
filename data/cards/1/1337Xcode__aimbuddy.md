# 1337Xcode/aimbuddy

⭐ 113 · C++ · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/1337Xcode/aimbuddy) · [官网](https://1337xcode.github.io/aimbuddy) · 个人维护

**Android 端全离线触屏射击游戏瞄准辅助应用**

面向触屏 3D 射击游戏的端侧视觉与控制应用：读取游戏画面，用神经网络（NCNN/TFLite/LiteRT 后端，CPU/GPU/Vulkan）检测人物并绘制标记，通过 Shizuku 或 root 启动的触摸助手注入一根额外手指，用反馈控制器把镜头转向最近目标。控制器从自身动作拟合游戏相机的增益与延迟，无需手动校准；全部推理与控制在手机本地运行，网络仅用于模型下载与更新检查。要求 Android 11+ 与 arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧目标检测：NCNN（CPU/Vulkan）与 TFLite（LiteRT，CPU/GPU）模型后端，另有实验性颜色匹配器
- 反馈控制器自动从自身动作拟合游戏相机增益与延迟，免手动校准
- 64x64 相位相关法从视频读取相机位移，并排除 UI、自身标记与已检测目标
- Shizuku/root 启动的触摸助手合并额外手指为虚拟触点

## 适用场景

- 为触屏瞄准有困难的玩家提供额外的瞄准辅助手指
- 在手机上对游戏画面进行实时人物检测与标记
- 研究端侧低延迟检测-跟踪-控制管线的实现

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L18: AimBuddy is built for players with low vision or motor impairments, for whom fast, precise aiming on a touchscreen 
> L25: |Sees with|An NCNN model on the CPU or through Vulkan, a TFLite model through LiteRT on the CPU or the GPU, or an e
> L45: AimBuddy is three programs: the app (Kotlin), a native library in the same process (C++), and a touch helper in a p

## 星数曲线

```mermaid
xychart-beta
    title "1337Xcode/aimbuddy 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 86 --> 115
    line [88, 89, 93, 92, 93, 96, 98, 102, 103, 105, 106, 108, 109, 110, 111, 112, 113, 113]
```

2026-11-22 88 → 2026-12-21 113（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `74122751baef` · [字段定义](../../DATASET.md)*

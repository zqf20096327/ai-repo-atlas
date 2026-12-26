# Srg719/Real-Time-WC_bremover

⭐ 5 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Srg719/Real-Time-WC_bremover) · 个人维护

**给直播/会议用户的实时摄像头 AI 背景替换工具**

Python 编写的实时网络摄像头背景替换工作室，使用 ONNX Runtime DirectML/CPU 运行 RobustVideoMatting（MobileNetV3）模型，结合 OpenCV YuNet 人脸检测。直播前执行一键校准（背景→人脸→身体），融合静态背景 Lab 抑制、连通域锚定、发丝去溢色等机制。内置约 200 KB DirectShow 虚拟摄像头驱动，输出可被 Zoom/Meet/Discord 选用；待机时显示隐私遮挡帘。基准在 i5-3470S + GT 1030 2 GB 上测得 CPU 60.96–87.34 ms、DirectML 50.38 ms。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键 Pre-Flight 校准：背景→人脸→身体三步分析
- RVM ONNX + 静态背景融合的多层防泄漏机制
- 内置 DirectShow 虚拟摄像头驱动，无需 OBS
- Camera Shield 隐私遮挡帘（Space 快捷键）

## 适用场景

- 视频会议/直播中实时替换摄像头背景
- 低配 Windows GPU 或纯 CPU 机器上运行抠图
- 待机或离开画面时防止房间画面泄漏

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L8: **Real-Time-WC_bremover** is a lightweight, **privacy-first** real-time AI webcam background replacement studio buil
> L10: Instead of cheap binary segmentation with blurry Gaussian halos—which leaks chairs, posters, and doorway motion—**R

## 星数曲线

```mermaid
xychart-beta
    title "Srg719/Real-Time-WC_bremover 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-07 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `729bbc2b9f7d` · [字段定义](../../DATASET.md)*

# urobots-io/anno

⭐ 14 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/urobots-io/anno) · 个人维护

**跨平台图像标注工具：为 AI 训练制作标注数据集**

基于 Qt 的跨平台（Windows/macOS/Ubuntu）图像与视频标注工具，支持点、圆、矩形、带旋转矩形、带孔多边形、折线、测量工具等多种标记类型，标记几何可逐帧变化（关键帧机制），支持 mp4/mov/avi 等视频格式与动图标注。项目文件为 JSON 格式并提供 JSON Schema，标记渲染可用 JavaScript 脚本自定义，标记属性间可配置依赖。安装途径为 release 预编译二进制或从源码构建（需 Qt 5.15/6、OpenCV、OpenEXR）。面向为深度学习准备图像标注数据的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 8+ 种标记类型，几何可跨帧关键帧变化（视频动态标记）
- JavaScript 渲染脚本自定义标记绘制，项目脚本可绘制覆盖层
- 项目文件为 JSON 格式并附带 draft-07 JSON Schema
- 提供 Windows 预编译安装包与源码构建两条安装途径

## 适用场景

- 为深度学习目标检测/分割任务制作图像标注数据
- 对视频帧序列进行带时间区间与动态几何的目标标注
- 需要自定义标记渲染与属性联动时的标注工作

## 场景标签

 · 领域:AI 数据标注工具

## 证据(README 行号)

> L2: Cross-platform tool for labeling image data.
> L5: ## Features
> L46: anno is a Qt application (Qt 5.15 or Qt 6). Images are loaded with OpenCV,

## 星数曲线

```mermaid
xychart-beta
    title "urobots-io/anno 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2026-12-31 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `0bc8b24764af` · [字段定义](../../DATASET.md)*

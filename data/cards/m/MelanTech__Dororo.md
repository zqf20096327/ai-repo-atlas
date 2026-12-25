# MelanTech/Dororo

⭐ 148 · GDScript · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/MelanTech/Dororo) · 组织维护

**基于 PySide6 与 live2d-py 的桌面宠物应用基础框架**

Dororo V2 是一个桌面宠物应用：加载 resources/models/ 下的 Live2D Cubism 3+ 模型，支持视线跟随鼠标、拖拽窗口、滚轮缩放、边缘吸附、点击穿透、托盘菜单与浮动工具栏（置顶、鼠标跟随、聊天、设置、退出），并以状态机播放 doroanim 动画片段。提供 start.sh 一键启动脚本与 macOS arm64 DMG 打包流程；macOS 渲染依赖本地编译的 live2d-py（需官方 Cubism SDK 与 CMake）。源码采用 GPL 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 加载 Live2D Cubism 3+ 模型并实现视线跟随鼠标
- 拖拽、缩放、屏幕边缘吸附与点击穿透的窗口交互
- 分层状态机驱动版本化 doroanim 动画片段播放
- 提供 macOS arm64 DMG 构建与签名/公证流程

## 适用场景

- 在桌面运行 Live2D 模型宠物并与鼠标互动
- 为 Live2D 模型制作带动画状态机的桌面应用
- macOS 上打包分发自定义 Live2D 桌面宠物

## 场景标签

 · 领域:桌面工具/桌面宠物

## 证据(README 行号)

> L3: Minimal PySide6 desktop-pet foundation using `live2d-py`.
> L19: - Provides toolbar actions for always-on-top, mouse-follow, chat, settings, and exit.

## 星数曲线

```mermaid
xychart-beta
    title "MelanTech/Dororo 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 147 --> 149
    line [148, 148]
```

2026-12-21 148 → 2026-12-25 148（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1091c48cefdd` · [字段定义](../../DATASET.md)*

# go-vgo/robotgo

⭐ 10,922 · Go · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/go-vgo/robotgo) · [官网](https://atomai.cc) · 个人维护

**Go 跨平台桌面自动化库：控制鼠标键盘、读屏与图像处理**

RobotGo 是 Golang 桌面自动化库，提供鼠标/键盘控制、屏幕读取、窗口句柄管理、位图与图像处理、全局事件监听等能力，定位为 RPA、自动化测试与 AI Computer Use 的基础库。支持 Mac/Windows/Linux 及 arm64/x86-amd64。默认经 Cgo 构建，需 C 工具链与平台库；另提供纯 Go 后端（win/mac/x11/wayland/libei 构建标签），无需 C 工具链但部分 API 不可用。另有商业版 RobotGo-Pro（含多语言绑定与技术支持，未开源）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 鼠标、键盘、屏幕读取、窗口管理、位图、全局事件监听等桌面自动化 API
- 双构建路径：Cgo 默认后端与纯 Go 后端（构建标签选择）
- 支持 Wayland（wlroots）与 libei（GNOME/KDE portal）后端
- macOS/Windows/Linux 跨平台，支持 arm64 与 x86-amd64

## 适用场景

- 用 Go 编写跨平台的 RPA 与 GUI 自动化脚本
- 桌面应用自动化测试
- 为 AI agent 提供 Computer Use 类的屏幕与输入控制底层能力

## 场景标签

`GUI 自动化` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L15: > Golang Desktop Automation, auto test and AI Computer Use.
> L16: > Control the mouse, keyboard, read the screen, process, Window Handle, image and bitmap and global event listener.
> L18: RobotGo supports Mac, Windows, and Linux; and robotgo supports arm64 and x86-amd64.

## 星数曲线

```mermaid
xychart-beta
    title "go-vgo/robotgo 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10910 --> 10924
    line [10911, 10914, 10915, 10914, 10913, 10912, 10913, 10914, 10915, 10914, 10917, 10916, 10917, 10918, 10920, 10921, 10920, 10921, 10922, 10923, 10922]
```

2026-11-26 10,911 → 2026-12-25 10,922（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `39c3aa808da4` · [字段定义](../../DATASET.md)*

# go-vgo/robotgo

⭐ 10,917 · Go · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/go-vgo/robotgo) · [官网](https://atomai.cc) · 个人维护 · 中文 README

**Go 跨平台桌面自动化库：控制鼠标键盘、读屏与窗口**

Go 语言的跨平台桌面自动化库，覆盖 macOS/Windows/Linux（arm64 与 x86-amd64），提供鼠标与键盘控制、屏幕读取与截图、位图处理、窗口句柄管理、全局事件监听及 OpenCV 图像处理示例，定位为 RPA、自动化测试与 AI Computer Use 的基础能力库。安装方式为 go get；默认经 Cgo 构建，需 C 编译器与平台库，同时提供纯 Go 后端（build tag 选择）免除 C 工具链，各后端有 API 限制。另有闭源的 Robotgo-Pro 版本与其他语言绑定。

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

- 鼠标、键盘、屏幕读取、位图、窗口管理与全局事件监听 API
- 支持 Cgo 与纯 Go 双后端，纯 Go 可交叉编译（build tag 选择）
- Linux 支持 X11、Wayland（wlroots）与 libei（GNOME/KDE）多种后端
- 提供 OpenCV 图像处理示例与 macOS 辅助功能/录屏权限说明

## 适用场景

- 用 Go 编写跨平台桌面 RPA 或 GUI 自动化脚本
- 自动化测试中模拟鼠标键盘操作并读取屏幕
- 为 Computer Use 类 Agent 提供底层输入与截屏能力
- 监听全局鼠标键盘事件做自动化流程触发

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: > Golang Desktop Automation, auto test and AI Computer Use.
> L16: > Control the mouse, keyboard, read the screen, process, Window Handle, image and bitmap and global event listener.
> L18: RobotGo supports Mac, Windows, and Linux; and robotgo supports arm64 and x86-amd64.

## 星数曲线

```mermaid
xychart-beta
    title "go-vgo/robotgo 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 10901 --> 10916
    line [10902, 10903, 10905, 10906, 10904, 10905, 10906, 10907, 10908, 10910, 10911, 10912, 10911, 10914, 10915, 10914, 10913, 10912, 10913, 10914, 10915, 10914, 10914]
```

2026-11-08 10,902 → 2026-12-08 10,914（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1f462e776ea1` · [字段定义](../../DATASET.md)*

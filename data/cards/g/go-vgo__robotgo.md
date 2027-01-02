# go-vgo/robotgo

⭐ 10,918 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/go-vgo/robotgo) · [官网](https://atomai.cc) · 个人维护 · 中文 README

**Go 跨平台桌面自动化/RPA 库，支持 AI computer use**

RobotGo 是 Golang 桌面自动化库：控制鼠标与键盘、读取屏幕、管理进程与窗口句柄、处理图像与位图、监听全局事件，定位为 RPA、自动化测试与 AI computer use 场景。支持 Mac、Windows、Linux，覆盖 arm64 与 x86-amd64。默认走 Cgo（需 C 编译器与平台库），另提供 tested 纯 Go 后端（build tag 选择 win/mac/x11/wayland/libei），各后端有功能限制（如纯 Go 无 CaptureScreen，Wayland 无全局光标位置协议）。安装通过 go get，另有 Pro 闭源版本提供多语言绑定与商业支持。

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

- 控制鼠标、键盘、读取屏幕、窗口句柄与全局事件监听
- 跨平台支持 Mac/Windows/Linux，含 arm64 与 x86-amd64
- 提供 Cgo 与纯 Go（CGO_ENABLED=0）两套构建后端
- 含 Bitmap 与 OpenCV 示例及位图/图像处理能力

## 适用场景

- 编写 Go 语言的桌面 RPA 流程
- 对 GUI 应用做自动化测试
- 为 AI computer use/agent 提供底层输入与屏幕操作能力
- 图像查找与位图处理的桌面脚本

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: > Golang Desktop Automation, auto test and AI Computer Use.
> L18: RobotGo supports Mac, Windows, and Linux; and robotgo supports arm64 and x86-amd64.
> L56: - **Default (Cgo):** `CGO_ENABLED=1`, a C compiler and the platform libraries below.

## 星数曲线

```mermaid
xychart-beta
    title "go-vgo/robotgo 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10912 --> 10924
    line [10913, 10914, 10915, 10914, 10917, 10916, 10917, 10918, 10920, 10921, 10920, 10921, 10922, 10923, 10922, 10921, 10919, 10920, 10918, 10918]
```

2026-12-04 10,913 → 2027-01-02 10,918（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7f4ce2ff855a` · [字段定义](../../DATASET.md)*

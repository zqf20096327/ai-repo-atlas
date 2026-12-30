# BieleckiLtd/IosScreenCaptureTool

⭐ 18 · C# · MIT · 推送 2026-12-19 · [GitHub](https://github.com/BieleckiLtd/IosScreenCaptureTool) · 组织维护

**通过 USB 在 Windows PC 上镜像与截取 iPhone/iPad 屏幕的工具**

面向 Windows 的 iOS 屏幕镜像工具：设备经 USB 连接后提供最高 60 fps 的实时预览，支持托盘常驻、断线自动重连、开机自启动，并可由任意终端通过 --capture-frame 命令毫秒级保存截图、通过 --self-test 做连接健康检查。运行依赖 iTunes 提供的 Apple USB 驱动，iOS 16 及以上设备需开启 Developer Mode，首次启动需管理员权限并自动下载 Python 3.12 与 pymobiledevice3。提供免安装的 win-x64 zip，也可用 .NET 10 SDK 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- USB 连接的实时屏幕镜像，1/5/25/30/60 fps 可选
- --capture-frame 命令行截图，供任意可执行进程并读文件的自动化工具调用
- 托盘常驻、断线自动重连、可选开机自启动
- --self-test 单命令验证设备连接，可用于 CI 流水线健康检查

## 适用场景

- 在 Windows 上实时查看 iOS 设备屏幕做调试
- 让 AI agent 截取设备屏幕画面并判断 UI 是否渲染正确
- 在 CI 中构建前后截图做视觉回归比较
- 无人工值守的设备屏幕异常检查

## 场景标签

 · 领域:开发者工具/移动测试

## 证据(README 行号)

> L3: Mirror your iPhone or iPad screen on your Windows PC over USB - no extra software on the device, no Wi-Fi needed.
> L11: - **Let AI see your screen** - GitHub Copilot, Claude, Codex, or any automation can call one command to capture a f
> L118: ## Using it with AI agents

## 星数曲线

```mermaid
xychart-beta
    title "BieleckiLtd/IosScreenCaptureTool 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-01 18 → 2026-12-30 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f104b135d7e7` · [字段定义](../../DATASET.md)*

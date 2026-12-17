# mobile-next/mobilecli

⭐ 346 · Go · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/mobile-next/mobilecli) · [官网](https://mobilenext.ai) · 组织维护 · 中文 README

**给开发者的 iOS/Android 设备与模拟器统一命令行管理工具**

Mobile Next 出品的跨平台 CLI，通过统一命令管理 iOS 真机、iOS 模拟器、Android 设备与模拟器：列设备、截图、mjpeg/H.264 屏幕流、点击与硬件按键控制、应用安装/卸载/清理、文件推送拉取、GPS 覆盖、崩溃报告与实时日志（JSON 行输出、可经 HTTP API 流式获取）、webview 检查（Chrome DevTools Protocol / Safari Web Inspector）。架构上每个命令与常驻 daemon 经 JSON-RPC unix socket 通信；iOS 端触控与 UI 树需在设备上运行 agent，Android 无需。npm 全局安装，并附带 SKILL.md 供 Claude Code 等 agent 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 CLI 覆盖 iOS 真机/模拟器与 Android 设备/模拟器的设备、应用、文件、日志管理
- 截图、屏幕流（mjpeg/H.264）、UI 树转储与触摸/按键控制
- iOS 需设备端 agent 支持触控与屏幕流，Android 经 UiAutomation 无需 agent
- 内置 Claude Code/SKILL.md 兼容的 agent skill，可自然语言驱动设备操作

## 适用场景

- 在自动化脚本中批量控制真机与模拟器（截图、安装应用、抓日志）
- 让编码 agent 通过 skill 执行 '截图' '点击登录按钮' 等移动设备操作
- 调试混合应用内嵌 webview 并执行 DOM 查询与 JavaScript
- 做移动应用无障碍检查（驱动 VoiceOver 读取标签与焦点顺序）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A universal command-line tool for managing iOS and Android devices, simulators, emulators and apps from Mobile Next.
> L66: ### Agent Setup 🤖
> L314: ## Claude Code Skill 🤖

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilecli 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 321 --> 348
    line [323, 324, 327, 328, 329, 330, 331, 332, 334, 336, 337, 338, 336, 338, 341, 342, 344, 345, 346]
```

2026-11-18 323 → 2026-12-17 346（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `72e7355bc1d3` · [字段定义](../../DATASET.md)*

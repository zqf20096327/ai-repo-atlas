# mobile-next/mobilecli

⭐ 350 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/mobile-next/mobilecli) · [官网](https://mobilenext.ai) · 组织维护

**面向开发者与 AI agent 的 iOS/Android 设备与模拟器管理命令行工具**

Mobile Next 出品的通用 CLI，统一管理 iOS/Android 真机、模拟器与仿真器：设备列表与启动/关机、截图与 H.264/MJPEG 视频流、屏幕点击与硬件按键控制、应用安装/启动/卸载、文件推送拉取、GPS 位置覆盖、崩溃报告与日志流、Webview 检查与 JavaScript 执行。通过 npm 安装，内置面向 Claude Code 等 SKILL.md 兼容 agent 的技能文件，供编程 agent 驱动设备自动化；后台常驻 daemon 缓存设备发现状态，并提供 JSON-RPC HTTP 接口。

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

- 统一管理 iOS/Android 真机、模拟器、仿真器的 CLI
- 支持截图、视频流、UI 树导出、点击输入与位置覆盖
- 提供 SKILL.md agent 技能，可被 Claude Code 等编程 agent 自动调用
- 后台 daemon 与 JSON-RPC HTTP API 支持日志流与自动化

## 适用场景

- 在命令行中批量管理 iOS/Android 设备、模拟器与应用
- 让编程 agent 自动完成截图、点击、UI 检查等设备操作
- 移动端自动化测试中获取设备日志与崩溃报告

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A universal command-line tool for managing iOS and Android devices, simulators, emulators and apps from Mobile Next.
> L319: This repo includes an agent skill (skills/mobilecli/SKILL.md) that teaches Claude Code (or any SKILL.md-compatible

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilecli 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 325 --> 352
    line [327, 328, 329, 330, 331, 332, 334, 336, 337, 338, 336, 338, 341, 342, 344, 345, 346, 347, 348, 350]
```

2026-11-22 327 → 2026-12-21 350（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `191b9704d423` · [字段定义](../../DATASET.md)*

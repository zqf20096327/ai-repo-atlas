# mobile-next/mobilecli

⭐ 351 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/mobile-next/mobilecli) · [官网](https://mobilenext.ai) · 组织维护

**面向开发者与 AI agent 的 iOS/Android 设备统一管理 CLI**

Mobile Next 出品的跨平台命令行工具，通过单一 CLI 管理 iOS 真机/模拟器与 Android 真机/模拟器：设备枚举与启停、截图与 H.264/mjpeg 屏幕流、触控与硬件按钮、应用安装管理、文件推送拉取、GPS 覆写、崩溃报告、日志流过滤、内嵌 Webview 检查。每条命令经后台 daemon（JSON-RPC over unix socket）维持设备发现与 iOS 隧道。仓库附带 SKILL.md 供 Claude Code 等 agent 驱动本工具做自动化。Android 依赖 PATH 中的 adb，iOS 模拟器功能依赖 Xcode Command Line Tools；iOS 触控/流/UITree 需设备端 agent。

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

- 单一 CLI 统一管理 iOS/Android 真机、模拟器与模拟器启停
- 截图、mjpeg/H.264 屏幕流、触控与 UI 树导出
- 应用管理、文件推送拉取、GPS 覆写、崩溃报告与日志流
- 附带 SKILL.md 供 Claude Code 等 agent 自动驱动

## 适用场景

- 脚本化批量管理 iOS 与 Android 设备和应用
- 让编码 agent 通过技能自动完成截图、点击等移动端操作
- 移动端自动化测试中抓取 UI 树与设备日志

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A universal command-line tool for managing iOS and Android devices, simulators, emulators and apps from Mobile Next.
> L66: ### Agent Setup 🤖
> L317: ## Claude Code Skill 🤖
> L319: This repo includes an agent skill (skills/mobilecli/SKILL.md) that teaches Claude Code (or any SKILL.md-compatible

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilecli 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 326 --> 353
    line [328, 329, 330, 331, 332, 334, 336, 337, 338, 336, 338, 341, 342, 344, 345, 346, 347, 348, 350, 351, 351]
```

2026-11-25 328 → 2026-12-24 351（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5cd55ccc5318` · [字段定义](../../DATASET.md)*

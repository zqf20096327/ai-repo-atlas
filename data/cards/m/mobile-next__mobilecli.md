# mobile-next/mobilecli

⭐ 355 · Go · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/mobile-next/mobilecli) · [官网](https://mobilenext.ai) · 组织维护

**统一管理 iOS/Android 设备、模拟器与应用的 CLI**

Mobile Next 出品的命令行工具，通过 adb/Xcode 工具链与自带 on-device agent 管理真机、模拟器与仿真器：列出/启停设备、截屏与视频流、触控与硬件按键、应用安装管理、文件推送拉取、GPS 覆写、崩溃报告、日志流与 Webview/Chrome/Safari 标签页检查。提供 JSON-RPC 守护进程与 HTTP API，可分配远程 iOS 设备。附 Claude Code/SKILL.md 兼容的 agent 技能，供编码 agent 驱动移动自动化。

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

- 跨 iOS/Android 真机与模拟器的设备、应用、文件、日志统一管理
- UI 树导出、触控、截屏与 mjpeg/H.264 屏幕流
- Webview 与 Chrome/Safari 标签页 DOM 查询与 JS 执行
- 提供 SKILL.md agent 技能供 Claude Code 等编码 agent 调用

## 适用场景

- 让编码 agent 自动操作模拟器：截屏、点击、填表
- 移动应用的自动化测试与设备调试
- 批量管理真机/模拟器上的应用与文件
- 检查 App 内嵌 Webview 的内容与可访问性

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A universal command-line tool for managing iOS and Android devices, simulators, emulators and apps from Mobile Next.
> L66: ### Agent Setup 🤖
> L319: This repo includes an agent skill (skills/mobilecli/SKILL.md) that teaches Claude Code (or any SKILL.md-compatible

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilecli 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 330 --> 358
    line [332, 334, 336, 337, 338, 336, 338, 341, 342, 344, 345, 346, 347, 348, 350, 351, 352, 354, 356, 355]
```

2026-12-02 332 → 2026-12-31 355（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c9563854dca6` · [字段定义](../../DATASET.md)*

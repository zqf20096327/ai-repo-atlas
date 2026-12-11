# mobile-next/mobilecli

⭐ 338 · Go · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/mobile-next/mobilecli) · [官网](https://mobilenext.ai) · 组织维护

**命令行管理 iOS/Android 真机、模拟器与应用，供开发者与 AI agent 使用**

Mobile Next 出品的跨平台 CLI，通过统一命令管理 iOS/Android 真机、模拟器、模拟器与应用：列出设备、截图、mjpeg/H.264 视频流、点击与按键控制、应用安装与进程管理、设备文件读写、GPS 位置覆盖、崩溃报告与日志流、内嵌 WebView 检查。架构上由常驻 daemon 维持设备发现与 iOS 隧道，CLI 与 daemon 走 JSON-RPC，另提供 HTTP API 与远程设备分配。附带 SKILL.md 技能，使 Claude Code 等兼容 agent 能自动驱动本工具。iOS 触控输入等功能需设备端 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 CLI 管理 iOS/Android 真机、模拟器与应用
- 截图、屏幕视频流、UI 树导出与触控/按键控制
- 设备文件读写、GPS 位置覆盖、崩溃报告与日志流
- 内置 SKILL.md 供 Claude Code 等 agent 驱动设备自动化

## 适用场景

- 让编码 agent 执行“截图模拟器”“点击登录按钮”等设备操作
- 自动化测试中控制真机与模拟器、抓取日志与崩溃报告
- 开发调试时检查应用内嵌 WebView 并执行 JavaScript
- 临时伪造设备 GPS 位置进行测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A universal command-line tool for managing iOS and Android devices, simulators, emulators and apps from Mobile Next.
> L316: This repo includes an agent skill (skills/mobilecli/SKILL.md) that teaches Claude Code (or any SKILL.md-compatible

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilecli 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 315 --> 340
    line [317, 318, 319, 323, 324, 327, 328, 329, 330, 331, 332, 334, 336, 337, 338, 336, 338, 338]
```

2026-11-12 317 → 2026-12-11 338（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b0ae72b99db6` · [字段定义](../../DATASET.md)*

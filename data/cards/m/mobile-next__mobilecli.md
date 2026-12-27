# mobile-next/mobilecli

⭐ 354 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mobile-next/mobilecli) · [官网](https://mobilenext.ai) · 组织维护

**管理 iOS/Android 真机、模拟器与应用的 CLI，供开发与 AI agent 驱动**

Mobile Next 出品的命令行工具，通过 npm 全局安装，覆盖设备列表、模拟器启动关闭、截图（PNG/JPEG）、mjpeg/H.264 屏幕流、触控与硬件按键输入、应用安装卸载、设备文件系统读写、GPS 位置覆写、崩溃报告获取、实时日志过滤流以及嵌入式 webview 检查。iOS 上触控与 UI 树等能力需在设备上运行 agent；所有设备命令经由后台 daemon 保持设备发现与 iOS 隧道存活，并通过 JSON-RPC unix socket 通信，另提供 HTTP API。仓库附带 SKILL.md 供 Claude Code 等 agent 自动驱动本工具。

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

- 跨 iOS/Android 真机与模拟器的统一 CLI：截图、录屏流、触控、应用与文件管理
- GPS 位置覆写与崩溃报告、过滤日志流
- UI 树导出（元素带 ref）与 webview/Safari/Chrome 标签页检查
- 附带 Claude Code Skill，agent 可通过 npx skills 安装后自动调用

## 适用场景

- 命令行自动化管理真机与模拟器（安装应用、抓截图、读日志）
- 让 Claude Code 等 coding agent 自然语言操作手机（点按、截图）
- 做移动端 UI 自动化与 webview 调试
- 通过远程分配的 iOS 设备执行测试任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A universal command-line tool for managing iOS and Android devices, simulators, emulators and apps from Mobile Next.
> L66: ### Agent Setup 🤖
> L68: Install `mobilecli` and add the skill so your coding agent knows how to use it:
> L317: ## Claude Code Skill 🤖

## 星数曲线

```mermaid
xychart-beta
    title "mobile-next/mobilecli 星数(近 20 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 328 --> 356
    line [330, 331, 332, 334, 336, 337, 338, 336, 338, 341, 342, 344, 345, 346, 347, 348, 350, 351, 352, 354]
```

2026-11-28 330 → 2026-12-27 354（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dc6220ce6069` · [字段定义](../../DATASET.md)*

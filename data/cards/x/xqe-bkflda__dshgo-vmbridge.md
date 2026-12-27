# xqe-bkflda/dshgo-vmbridge

⭐ 17 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xqe-bkflda/dshgo-vmbridge) · [官网](https://github.com/xqe-bkflda/dshgo-vmbridge#readme) · 个人维护 · 中文 README

**DSH 手机插件：让 AI 通过 adb 操控 AndVM 安卓虚拟机**

DSH Go 手机 App 的本地插件，运行在 DSH 的 proot Ubuntu 环境中，通过 adb 驱动 AndVM（基于 Android AVF 的免 root 虚拟机）里的 Android 12，并提供 22 个 vm_* 工具供 AI 直接调用，覆盖屏幕观察（vm_screen/vm_screenshot）、触控与键盘操作（vm_tap/vm_text 等）、App 安装管理、root shell 与文件推拉。因虚拟机 gralloc mapper 缺失导致 screencap 不可用，截图依赖随附的 Shot.apk（AccessibilityService takeScreenshot，API 30+）。仅支持 AndVM，端口每次重启虚拟机会变。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 个 vm_* 工具覆盖观察、触控、按键、App 管理与 root shell
- 操作后自动重读屏幕，返回更新后的元素列表
- 附 17KB Shot.apk，用无障碍 takeScreenshot 绕过虚拟机中 screencap 不可用的问题
- 支持自动扫描 32768–60999 端口连接 adb

## 适用场景

- 让 AI 代为查看和操作手机上的安卓虚拟机界面
- AI 自动化安装、启动、卸载虚拟机里的应用
- 通过自然语言指令完成虚拟机内的截图与文件传输

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **DSH 手机端插件** · 让 AI 直接操控 **AndVM** 里的 Android 虚拟机：看屏幕、点按钮、敲键盘、跑 root shell、装 APK、截图。
> L22: 插件跑在 DSH 的 proot 环境里，通过 `adb` 驱动那台虚拟机，把这些能力注册成 AI 可以直接调用的工具。
> L99: ## 工具清单（22 个）

## 星数曲线

```mermaid
xychart-beta
    title "xqe-bkflda/dshgo-vmbridge 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 18
    line [3, 4, 5, 6, 8, 10, 11, 12, 13, 15, 16, 17]
```

2026-12-03 3 → 2026-12-27 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `521abc493765` · [字段定义](../../DATASET.md)*

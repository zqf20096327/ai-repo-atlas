# xqe-bkflda/dshgo-vmbridge

⭐ 19 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xqe-bkflda/dshgo-vmbridge) · [官网](https://github.com/xqe-bkflda/dshgo-vmbridge#readme) · 个人维护 · 中文 README

**DSH Go 插件：让 AI 通过 adb 操控 AndVM 里的 Android 虚拟机**

dshgo-vmbridge 是 DSH Go 的手机端本地插件，运行在 DSH 的 proot Ubuntu 中，通过 adb 驱动 AndVM 里的 Android 12 虚拟机，把屏幕读取、点击滑动、文本输入、应用管理、root shell、文件推拉、截图等能力注册为 27 个 vm_* 工具供 AI 模型调用。支持多实例注册与 4 个批量并发工具，截图依赖自带的 Shot.apk（无障碍 takeScreenshot 方案）。前提是手机上已装 AndVM 与 Magisk，插件本身不提供虚拟机。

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

- 27 个 vm_* 工具：看屏幕、点/滑/输入、装卸 APK、root shell、文件推拉、截图
- 多实例与批量工具：注册多台 AndVM，一条命令并发操作全部
- 通过 Shot.apk 的无障碍 takeScreenshot 绕过 AndVM gralloc 缺陷实现截图
- 操作类工具执行完自动重读屏幕，返回新 screen

## 适用场景

- 让 AI 帮我操作手机里的某个 App
- 批量在多台虚拟机里做同一件事
- 自动化重复点击
- 跑需要 root 的调试命令

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: > 手机本身没 root —— 靠 AndVM 开一台带 Magisk root 的 Android 12，插件跑在 DSH 的 proot Ubuntu 里，用 `adb` 驱动它，把能力注册成 AI 能直接调用的工具。
> L30: AI 模型通过 `vm_*` 工具发指令，插件在 DSH 的 proot Ubuntu 里用 `adb` 把指令送到 AndVM 里的 Android 12。于是 AI 能自己看界面、点按钮、打字、装应用、跑 root 命令、截图
> L156: ## 工具清单（27 个）

## 星数曲线

```mermaid
xychart-beta
    title "xqe-bkflda/dshgo-vmbridge 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 20
    line [3, 4, 5, 6, 8, 10, 11, 12, 13, 15, 16, 17, 18, 19, 19]
```

2026-12-04 3 → 2027-01-02 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c5eaa8bcecc4` · [字段定义](../../DATASET.md)*

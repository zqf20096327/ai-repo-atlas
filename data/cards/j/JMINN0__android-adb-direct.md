# JMINN0/android-adb-direct

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/JMINN0/android-adb-direct) · 个人维护 · 中文 README

**DSH Go 插件：让手机内的 AI Agent 获得本机 adb shell 控制手机**

运行于 DSH Go 手机端 proot Ubuntu 环境的插件，提供 6 个 adb_* 工具（设备列表、shell、装包、logcat、截图、重连），使 Agent 能对所在手机执行 uid 2000 命令、安装 APK、读日志和截图。连接走回环地址 127.0.0.1:5555，配对后关 Wi-Fi 仍可用；ensure() 不调用 adb tcpip，避免重启 adbd 踢掉 Shizuku 等已有客户端。无 root、无构建步骤。README 明确说明无命令拦截与白名单，需注意风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个工具：adb_devices/shell/install/logcat/screencap/reconnect
- 回环连接不依赖局域网，关 Wi-Fi 可用；不重启 adbd，保留 Shizuku 等连接
- 配对码由 AI 截图 + OCR 自行读取，无需人工转述
- 纯 ESM JS，无构建步骤与 npm install

## 适用场景

- 让 Agent 在手机内连续自动执行 shell 命令操作设备
- Agent 自主完成 APK 安装、日志过滤与屏幕截图
- 需要 adb 能力但不打断 Shizuku/GKD 等现有连接的场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L53: DSH Go 跑在手机上的 proot Ubuntu 里。这个插件让它能用 `adb` 命令操作**它自己所在的这台手机**：
> L189: > **工具怎么触发？** 这些工具是给 Agent 用的，不是给人敲的。你正常说话，Agent 自己决定调用哪个。你也可以直接点名："用 adb_shell 执行 getprop ro.product.model"。
> L282: 执行 shell 命令。最常用的一个。**没有拦截、没有白名单、没有二次确认。**

## 星数曲线

```mermaid
xychart-beta
    title "JMINN0/android-adb-direct 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `15366d0f19d3` · [字段定义](../../DATASET.md)*

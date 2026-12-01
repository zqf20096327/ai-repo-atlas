# lejw0925/android-virtual-screen

⭐ 43 · Kotlin · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/lejw0925/android-virtual-screen) · 个人维护 · 中文 README

**给 AI Agent 提供独立 Android 虚拟屏，用户可随时接管**

一款 Android 应用，为 AI Agent 创建独立虚拟显示，并在手机上运行带 Bearer Token 认证的 MCP 服务。Agent 通过 19 个 MCP 工具在虚拟屏中发现、启动和操作应用，输入被严格限定在该虚拟显示；用户主屏可继续使用，通过画中画只读预览查看进度，或通过通知/全屏接管撤销远程控制租约。权限后端支持 Root 或 Shizuku/Stellar，网络接入支持回环、局域网、Tailscale、frpc 与 Cloudflare Tunnel，MCP 与隧道默认关闭。发布 APK 要求 Android 13+，非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 MCP 工具，覆盖控制权、显示、应用、观察、输入与条件等待
- 画中画只读预览与通知接管，接管即撤销远程控制租约
- Root 与 Shizuku/Stellar 两种权限后端共用同一虚拟显示引擎
- Bearer Token 认证、独占控制权租约与观察 ID 回执防过期重放

## 适用场景

- 让 Agent 在手机的独立虚拟屏上代为操作应用
- Agent 远程操作时在主屏通过画中画查看进度并随时接管
- 通过 Tailscale 或公网隧道远程连接手机上的 MCP 服务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: 虚拟屏是一款 Android 应用，为 AI Agent 建立独立虚拟显示，并在手机上运行经过认证的 MCP 服务。Agent 可以在虚拟屏中发现、启动和操作应用；你可以继续使用手机主屏，并随时查看、接管或停止操作。
> L26: - **19 个 MCP 工具**：覆盖控制权、显示、应用、观察、输入和条件等待。树观察可以省略截图；新鲜观察 ID 和会话回执用于拒绝过期操作、查询不确定结果而不重放输入。
> L43: 4. 把手机生成的 Bearer Token 放进 MCP 客户端配置：

## 星数曲线

```mermaid
xychart-beta
    title "lejw0925/android-virtual-screen 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-23", "2026-11-29", "2026-12-01"]
    y-axis "stars" 13 --> 45
    line [23, 28, 31, 15, 37, 38, 39, 40, 42, 43, 43]
```

2026-10-29 23 → 2026-12-01 43（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `35c9e15a3f90` · [字段定义](../../DATASET.md)*

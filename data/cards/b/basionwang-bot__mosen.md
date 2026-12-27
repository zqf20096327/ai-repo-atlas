# basionwang-bot/mosen

⭐ 20 · Kotlin · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/basionwang-bot/mosen) · [官网](https://basion.wang/mosen/) · 个人维护 · 中文 README

**跨端持久化 AI 伙伴工作系统，含沙箱与电话终端开源框架**

Mosen 是覆盖 Web、桌面（macOS/Windows/Linux）、移动（iOS/Android）与硬件终端的持久化 AI 伙伴系统：每位伙伴具有连续身份、Markdown 长期记忆、定时例行任务与 Ask/Auto/Never 三级审批边界。本仓库以 Open-Core 方式开源核心框架，包括免 Root 安卓电话终端、提供商中立沙箱框架与安全守卫、60fps 跨端表情引擎、端侧节点 SDK 与 ESP32/树莓派固件；云端多租户编排与主客户端工程闭源，通过托管服务与安装包提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 免 Root 安卓电话终端（Kotlin/Compose，UID 2000 纯数字通话）
- 提供商中立 SandboxProvider 接口与逃逸命令安全守卫
- 零依赖 60fps 跨端表情引擎 boopface（Web/RN/Compose/ESP32）
- node-sdk 自动发现 6 款本地编程 CLI 并桥接为端侧工具节点

## 适用场景

- 在桌面与手机多端接续使用同一个 AI 伙伴并保留长期记忆
- 复用沙箱框架或表情引擎到自己的 Agent 项目
- 用闲置安卓机让 AI 伙伴拨打和接听经批准的电话

## 场景标签

`Agent 记忆` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L29: **Mosen** 是横跨 **Web**、**桌面端（macOS / Windows / Linux）**、**原生移动端（iOS / Android）** 与 **硬件/电话终端** 的持久化 AI 伙伴工作系统。
> L31: 每一位 Mosen 伙伴都拥有连续统一的身份、一台真实可持续工作的电脑、人类随时可审阅编辑的 Markdown 长期记忆、定时例行任务（Routines）以及严格可控的三级审批边界（`Ask` · `Auto` · `Never`
> L36: - **核心框架半开源（Open-Core · Apache-2.0）**：把最硬核的**安卓免 Root 电话终端**、**提供商中立沙箱框架与安全守卫**、**跨端 60fps 灵动表情引擎**、**端侧节点安全桥接 SDK*

## 星数曲线

```mermaid
xychart-beta
    title "basionwang-bot/mosen 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 3 --> 21
    line [4, 9, 12, 13, 15, 16, 17, 18, 19, 20]
```

2026-12-12 4 → 2026-12-27 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5eafbd7e31e9` · [字段定义](../../DATASET.md)*

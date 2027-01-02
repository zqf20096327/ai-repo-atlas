# basionwang-bot/mosen

⭐ 24 · Kotlin · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/basionwang-bot/mosen) · [官网](https://basion.wang/mosen/) · 个人维护 · 中文 README

**跨端持久化 AI 伙伴工作系统：Web/桌面/移动/硬件全平台覆盖**

Mosen 是横跨 Web、macOS/Windows/Linux、iOS/Android 与电话/硬件终端的持久化 AI 伙伴系统：每位伙伴拥有连续身份、可远程操控的电脑、Markdown 长期记忆、定时例行任务与 Ask/Auto/Never 三级审批边界。本仓库以 Open-Core 方式开源核心框架（Apache-2.0），包括 CoreAudio 虚拟麦远控语音套件、免 Root 安卓电话终端、沙箱中立框架、60fps 表情引擎、端侧节点 SDK 与 ESP32/树莓派固件；云端多租户编排与主客户端完整工程闭源，经托管服务提供。TypeScript 核心包零第三方运行时依赖，需 Node.js >= 22 与 pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地直连调度 Claude Code、Codex、Gemini CLI 等 6 款编程 CLI，云端沙箱无缝交棒
- 开源 CoreAudio 免重启虚拟麦驱动与 CallKit 原生语音来电链路
- 免 Root 安卓电话终端（UID 2000 助手 + InCallService）可拨打/接听真实运营商电话
- 三级审批边界（Ask/Auto/Never）与沙箱逃逸原语拦截守卫

## 适用场景

- 在桌面/手机多端接续同一个 AI 伙伴的长期任务
- 用闲置安卓机作为 AI 代拨真实电话的终端
- 把语音直通、表情引擎等模块拆出复用到自己的 Agent 项目
- 用 ESP32 拍拍键做桌面端物理审批

## 场景标签

`Agent 记忆` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L29: **Mosen** 是横跨 **Web**、**桌面端（macOS / Windows / Linux）**、**原生移动端（iOS / Android）** 与 **硬件/电话终端** 的持久化 AI 伙伴工作系统。
> L33: - **双引擎算力 · 本机 CLI 零差价直连**：配对你的个人电脑，直接在本地代码仓库中无差价调度已登录的 **Claude Code**、**OpenAI Codex**、**Antigravity**、**Gemini C
> L54: 我们坚持**透明坦诚的半开源策略**：核心工程骨架、端侧安全边界、跨端视觉引擎、沙箱中立抽象与独立电话/硬件终端全部以 **`Apache-2.0`** 开源在本仓；云端多租户编排、商业计费与完整主客户端工程留在闭源仓库，通过官方

## 星数曲线

```mermaid
xychart-beta
    title "basionwang-bot/mosen 星数(近 14 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 26
    line [4, 9, 12, 13, 15, 16, 17, 18, 19, 20, 21, 23, 24, 24]
```

2026-12-12 4 → 2027-01-02 24（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a28e2866d945` · [字段定义](../../DATASET.md)*

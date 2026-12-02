# WSK-build/DSHBox

⭐ 807 · Kotlin · GPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/WSK-build/DSHBox) · [官网](https://wsk-build.github.io/DSHBox/) · 个人维护 · 中文 README

**在安卓手机本地运行或远程连接 DeepSeek Harness 的随身 AI 工作台**

开源 Android 应用，为 DeepSeek Harness（DSH）提供移动端载体：本地通过 PRoot + Debian 沙箱内嵌运行 DSH 0.2.2-rc.2，或扫码/粘贴配对远程连接其他设备上的 DSH。配套终端、文件管理器、内嵌浏览器自动化（24 项工具）与手机操控 Pilot（40 项能力，含无障碍/Shizuku/直连三通路与逐项审批），提供系统 WebView 与内置 GeckoView 158 双渲染 APK 变体。要求 Android 10+ ARM64，日常使用无需 Root 或 Termux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地内嵌 PRoot + Debian 沙箱运行 DSH，DSH 源码零修改
- 远程连接支持扫码/配对链接、代理/直连与多设备分组管理
- browser-use 插件向 DSH 开放 24 项网页操作工具
- Pilot 提供 40 项手机操控能力与禁止/审批/完全访问三档权限

## 适用场景

- 在手机或平板上本地运行 DSH 处理任务
- 远程连接电脑上的 DSH 并在移动端继续会话
- 让 AI 通过浏览器自动化完成网页操作任务
- 通过受控审批让 AI 助手操控手机应用

## 场景标签

 · 领域:AI 工具/移动端客户端

## 证据(README 行号)

> L16: **DSHBox** is an open-source mobile app for **DeepSeek Harness (DSH)**. It can run DSH locally on your phone or tab
> L27: |本地运行|在移动端装配 PRoot + Debian 沙箱，内置 Node.js 与 DSH `0.2.2-rc.2` 运行层，本地运行 DSH|
> L28: |远程连接|扫码或粘贴配对链接，连接同一局域网或公网上的 DSH；支持代理 / 直连与多设备管理和切换|

## 星数曲线

```mermaid
xychart-beta
    title "WSK-build/DSHBox 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 563 --> 829
    line [585, 610, 616, 627, 643, 657, 672, 690, 709, 730, 736, 745, 755, 765, 771, 778, 787, 788, 791, 799, 807]
```

2026-11-08 585 → 2026-12-02 807（+222）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `de0f29b921c0` · [字段定义](../../DATASET.md)*

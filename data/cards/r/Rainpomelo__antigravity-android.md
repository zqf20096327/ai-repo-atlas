# Rainpomelo/antigravity-android

⭐ 26 · Kotlin · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/Rainpomelo/antigravity-android) · 个人维护 · 中文 README

**在 Android 手机上运行 Antigravity CLI AI 代理的原生客户端**

Antigravity CLI 的原生 Android 客户端，用 Kotlin 与 Jetpack Compose 构建，面向 ARM64 设备。通过 ACP 协议在手机本地运行 Antigravity CLI 内核，支持普通/Root 模式、多会话并发与插话、工具执行时间线、并行子智能体展示、MCP/Skills/插件市场管理、应用内内核热更新与双语界面。安装分 lite（复用已有内核）与 full（内置内核）两种 APK；从源码编译需 JDK 17、Android SDK 与 Gradle，且 libagy.so 因超出 GitHub 单文件限制未随仓库分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 协议在手机本地运行 Antigravity CLI（普通/Root 双模式）
- 多会话并发、插话纠偏与工具执行时间线追踪
- 管理 MCP、Skills、Hooks 与插件市场接入
- 提供 lite/full 双 APK 与应用内内核热更新

## 适用场景

- 在 Android 手机上运行 Antigravity CLI 的 AI 代理任务
- 按工作区分组管理多个并发代理会话
- 在手机端审批与追踪代理的工具执行过程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Antigravity CLI 的原生 Android 客户端（Jetpack Compose，ARM64）。
> L15: - **双模式本地引擎与启动体验**：在手机本地通过 ACP 协议运行 Antigravity CLI，支持普通 / Root 模式切换与后台静默保活（从最近任务划掉即彻底停止）；冷启动配有流光胶囊阶段提示与 Gemini 星标滚

## 星数曲线

```mermaid
xychart-beta
    title "Rainpomelo/antigravity-android 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 27
    line [23, 25, 26, 26]
```

2026-12-28 23 → 2027-01-02 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `316b11f5b37c` · [字段定义](../../DATASET.md)*

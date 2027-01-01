# tony-sha/opendive

⭐ 9 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tony-sha/opendive) · [官网](https://tony-sha.github.io/opendive/) · 个人维护 · 中文 README

**开源 macOS 桌面 AI Agent，替代 OpenAI Skydive**

OpenDive 是面向 macOS（14+，Apple Silicon）的原生菜单栏桌面 Agent 应用：以 Swift/AppKit 外壳捆绑 arm64 Node 运行时，无需额外依赖。核心包括多通道混合执行引擎（含 CDP 通道）、多显示器 Liquid Glass HUD 与 Confirm Ring 审批、全双工 Live Companion（Beta）、本地 SQLite 桌面记忆（0600 权限）、多步工作流引擎、自适应模型路由与内置 16 场景/48 格评测矩阵。安装方式为 DMG、Homebrew Cask 或源码构建；发布包未经 Apple 公证，首次启动需手动清除隔离属性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 通道混合执行引擎，含免聚焦 Chrome/Arc CDP 控制
- 三级审批策略（Confirm Ring）与零隐式麦克风保护
- 100% 本地 SQLite 桌面记忆与隐身模式隔离
- 内置 16 场景/48 格跨模型评测矩阵（npm run eval:matrix）

## 适用场景

- 在 macOS 上用自然语言驱动桌面与浏览器自动化
- 录制点击/按键生成参数化宏并回放
- 通过语音+视觉的 Live Companion 实时交互
- 本地运行多模型桌面任务评测与排行榜

## 场景标签

`浏览器自动化` `GUI 自动化` `工作流自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L34: **OpenDive (`opendive`)** is an open-source native macOS alternative to OpenAI Skydive featuring a **2–30× faster 4
> L54: - **Optional Full-Duplex Live Companion (Beta)**: Real-time multimodal voice + vision companion supporting **Qwen3.
> L66: - **Zero Implicit Mic & 3-Tier Approval Policy**: Microphone activates strictly on explicit user action. Target-anc

## 星数曲线

```mermaid
xychart-beta
    title "tony-sha/opendive 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 10
    line [3, 5, 7, 8, 9, 9]
```

2026-12-19 3 → 2027-01-01 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dc0afed48a04` · [字段定义](../../DATASET.md)*

# hl-yang96/PhoneDive

⭐ 7 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hl-yang96/PhoneDive) · 个人维护 · 中文 README

**从 Mac 以流式语音与视觉控制 Android 手机的 agent**

面向手机操作的 agent 应用：Mac 端通过 scrcpy/ADB 驱动 USB 连接的 Android 手机，支持流式语音输入——边说边执行，可随时补充条件或人工接管。采用 actor/planner 并行机制，后台规划器跟踪证据并审查结果；视觉上下文按片段增量追加并由后台摘要历史。模型接入支持本地 Codex CLI（ChatGPT 登录）或 OpenAI/DeepSeek API。当前为监督期 alpha，要求 macOS 14+、Python 3.12、Swift 命令行工具与 ADB，从源码构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 流式输入：基于部分转写即开始执行，可边说边补充指令
- actor 与 planner 并行：操作手机的同时后台规划与审查
- 上下文分段增量追加观察，后台摘要历史以延长上下文
- 支持本地 Codex CLI 或 OpenAI/DeepSeek API 接入

## 适用场景

- 用自然语言语音指挥手机完成屏幕操作任务
- 在 Mac 上镜像并观察手机操作，随时点击/拖拽接管
- 跨多个应用组合执行查询类任务（如比价、排期筛选）

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A phone-native alternative to OpenAI Skydive.**
> L15: - **Streaming input.** Start acting on partial transcripts; keep adding conditions and corrections as you speak.
> L22: Currently: **Mac app + USB-connected Android phone**. Requires macOS 14+, Python 3.12, Swift command-line tools and

## 星数曲线

```mermaid
xychart-beta
    title "hl-yang96/PhoneDive 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 8
    line [3, 4, 7, 7]
```

2026-12-26 3 → 2026-12-31 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d83451b6d0e7` · [字段定义](../../DATASET.md)*

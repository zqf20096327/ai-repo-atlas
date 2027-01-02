# aixtin/nyral

⭐ 14 · Kotlin · MIT · 推送 2026-12-29 · [GitHub](https://github.com/aixtin/nyral) · [官网](https://atin.asia/nyral/) · 个人维护 · 中文 README

**Android 本地个人 AI 代理：长期记忆+自写日记+25+工具**

运行在 Android 手机上的个人 AI 代理：对话与长期记忆存于本地 SQLite，按语义检索；后台“史官”每天把内容归档成可翻页的日记本；内置 25+ 工具（网页、浏览器、文件、SSH、shell、MCP、定时任务），可在执行时请求权限并可拒绝操作；通过桥接已有 Termux 获得工具链（root 走身份桥接，非 root 走 RUN_COMMAND）。无账号，数据留在设备，需自带模型 API key，支持任意 OpenAI 兼容端点。以 APK 分发，Android 12+ arm64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite 长期记忆与知识库，按语义召回
- 后台史官每日归档生成日记本书
- 25+ 内置工具与 MCP，权限在工作时逐次请求
- 桥接已有 Termux 提供工具链，非 root 用 RUN_COMMAND

## 适用场景

- 在手机上运行一个有长期记忆的个人 AI 助手
- 让代理通过 SSH/Termux 执行远程与本地运维操作
- 自带 key 接任意 OpenAI 兼容模型端点，数据不出设备

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A personal AI agent that lives on your Android phone — with memory, a diary, and hands.**
> L30: - **Hands, with a gate.** 25+ built-in tools: web, browser, files, SSH, shell, MCP, scheduled tasks. Permissions ar
> L37: 2. Pick a provider (DeepSeek / GLM / MiMo built in, or any OpenAI-compatible endpoint) and paste your key.

## 星数曲线

```mermaid
xychart-beta
    title "aixtin/nyral 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-25", "2027-01-02"]
    y-axis "stars" 10 --> 16
    line [11, 13, 14, 15, 14, 14]
```

2026-12-04 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `36e51618b578` · [字段定义](../../DATASET.md)*

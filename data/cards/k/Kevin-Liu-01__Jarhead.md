# Kevin-Liu-01/Jarhead

⭐ 93 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Kevin-Liu-01/Jarhead) · [官网](https://jarhead.kevinliu.studio) · 个人维护

**语音指挥 AI 代理替你操作 Mac 的 macOS 助手**

macOS 14+ 上的语音助手：说出唤醒词"jarhead"并通过 Touch ID 验证后，语音引擎 GPT-Live-1 边听边说、可随时打断；实际工作交给可配置的"大脑"（Codex、Claude Code、OpenAI 兼容 API 或本地模型），由 Swift 辅助程序通过 71 个工具执行点击、键入等操作。提供策略门控（运行/确认/拒绝）、追加式操作账本、刘海屏 ASCII 角色显示、多线程并行任务与本地唤词识别。安装脚本会检查 Apple silicon、Xcode 16、Node 24 与 pnpm 10，但不代为安装这些依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPT-Live-1 全双工语音，说话中途可打断
- 大脑可切换：Codex/Claude Code/anthropic-api/OpenAI 兼容/Ollama 等本地模型
- 71 个工具十个类别操作 Mac，AX-first 按控件标签点击
- 每步操作写入只追加账本 ~/.jarhead/ledger

## 适用场景

- 双手离开键盘，用语音让 AI 替我操作 Mac 上的应用
- 让本地模型或已有的 Codex/Claude Code 订阅驱动电脑操作
- 同时开多个线程并行处理不同任务并随时查看进度

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10:  A voice assistant that uses your Mac for you.
> L57: - 🧠 **The brain is a setting.** `codex` (your ChatGPT login, a resident `codex app-server` thread; Jarhead finds th
> L58: - 🖱️ **Uses the Mac.** 71 tools in ten families: computer (screen, mouse, keyboard) · desktop (apps, windows, contr

## 星数曲线

```mermaid
xychart-beta
    title "Kevin-Liu-01/Jarhead 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 100
    line [30, 31, 34, 38, 75, 83, 89, 93, 94, 93, 93]
```

2026-12-03 30 → 2027-01-02 93（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `49556fa873e8` · [字段定义](../../DATASET.md)*

# saphid/TokenBar

⭐ 10 · Swift · MIT · 推送 2026-05-18 · [GitHub](https://github.com/saphid/TokenBar) · 个人维护

**macOS 菜单栏 AI token 用量与花费监控工具**

TokenBar 是一款纯 Swift 编写的 macOS 菜单栏应用，扫描本机已安装的 AI 工具并监控其 token 消耗与花费。它通过 provider API 读取 Cursor、Claude Code、OpenAI/ChatGPT、GitHub Copilot 等工具的用量与预算数据，API key 存入 macOS Keychain；对 Aider、Ollama、Windsurf 等十余个工具做安装存在检测（presence monitoring）。零依赖、无 Electron 与 web view，从源码 make install 构建为 /Applications 下的 .app，要求 macOS 14+ 与 Swift 5.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动扫描系统检测已安装的 AI 工具并启用对应 provider
- 通过 provider API 实时追踪 token 消耗与花费，支持月度预算设置
- API key 存储在 macOS Keychain，不以明文保存
- 纯 Swift 实现，零依赖、无 Electron/web view

## 适用场景

- 在菜单栏查看 Cursor、Claude Code 等 AI 编码工具的用量与花费
- 为多个 AI 工具设置月度预算并监控消耗
- 盘点本机安装了哪些 AI CLI 工具与扩展

## 场景标签

 · 领域:开发者工具/用量监控

## 证据(README 行号)

> L11: TokenBar is a lightweight macOS menu bar app that tracks token usage and spending across your AI coding tools. It a
> L19: - **Real-time usage tracking** -- monitors token consumption and cost via provider APIs
> L66: - macOS 14 (Sonoma) or later

## 星数曲线

```mermaid
xychart-beta
    title "saphid/TokenBar 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a5c605b2f894` · [字段定义](../../DATASET.md)*

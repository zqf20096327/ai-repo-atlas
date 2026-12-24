# Mukicheung/SymHost

⭐ 160 · Swift · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Mukicheung/SymHost) · 个人维护 · 中文 README

**围绕本机 AI 编程工具的记忆检索、交互客户端与 Token 账单套件**

由四个子模块组成的本地运行开源套件：ai-token-ledger 扫描本机 Antigravity、Claude Code、Codex CLI 会话并按官方 API 标价核算 Token 账单；palimpsest/chat-recall 将 AI 会话存入 SQLite FTS5 + CJK Bigram 索引做跨会话记忆检索并可挂载进 Antigravity 与 Claude Code；agy-suite 提供三栏网页工作台与 macOS 汉化；ai-town 提供桌面总控台、同步网关与 SwiftUI iOS 26 客户端。通过一键脚本启动，iOS 端编译需 macOS + Xcode 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描去重本机 Antigravity/Claude Code/Codex CLI 会话并核算美元与人民币 Token 账单
- SQLite FTS5 + CJK Bigram 本地记忆检索库，零 pip 依赖，可挂载为 Claude Code/Antigravity 技能
- 三栏网页工作台支持三套主题与 Android/iOS 全屏 PWA 客户端
- 各子模块内置 AGENTS.md 说明，可将代码包直接交给 AI 编程工具重构

## 适用场景

- 统计我在多个 AI 编程 CLI 上消耗的 Token 与账单
- 让 Claude Code 在新会话中联想检索我过往的提问与回答
- 在手机上查看本机 AI 会话与多机状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: 这是一套运行在你自己电脑上的个人 AI 原生交互、长期记忆与算力账单底座。它不把工作流寄生在第三方聊天软件里，而是直接围绕你本机的 AI 编程与桌面环境（Google Antigravity、Claude Code、OpenAI C
> L45: - **留白系统 · 轻量记忆检索库（`palimpsest/chat-recall/`，推荐首选）**
> L51: - **我们的 AGY（`agy-suite/`）**

## 星数曲线

```mermaid
xychart-beta
    title "Mukicheung/SymHost 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 90
    line [9, 83]
```

2026-12-23 9 → 2026-12-24 83（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8fe1b35a0d30` · [字段定义](../../DATASET.md)*

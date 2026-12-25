# serefkaynak/AITokenBar

⭐ 5 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/serefkaynak/AITokenBar) · [官网](https://serefkaynak.github.io/AITokenBar/) · 个人维护

**macOS 菜单栏工具：查看各 AI 工具的 token 用量、限额与成本**

用 SwiftUI 编写的原生 macOS 菜单栏应用，聚合 Claude Code、ChatGPT（Codex CLI）、GitHub Copilot、OpenRouter、Ollama、Gemini CLI、Qwen Code、Cursor 等数据源的 token 用量与套餐限额，以双层圆环显示 5 小时/周限额，提供每日用量历史（7 天至 1 年）、按来源/模型/项目的分解、基于模型价格的估算成本、80%/95% 限额通知与预算告警。可读取本地会话文件与 Admin API；订阅套餐下的成本为 API 等价估算而非实际账单。以签名公证的 DMG 与 Homebrew cask 分发，要求 macOS 14+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单栏双层圆环显示 5 小时与周限额，数据同 Claude Code 的 /usage
- 聚合 12 个数据源（Claude Code、ChatGPT、Copilot、OpenRouter、Ollama、Gemini CLI、Qwen Code 等）
- 7/30/90 天与 1 年用量历史，按来源/模型/项目分解，本地保存 400 天
- 80%/95% 限额通知、每日/每月预算告警与服务事故提示

## 适用场景

- 追踪我在多个 AI 编码工具上的 token 用量与套餐限额
- 为团队或个人设置每日/每月成本预算并接收告警
- 查看按模型和项目分解的历史用量与 API 等价成本

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: A native SwiftUI app that shows your AI token usage in the macOS menu bar. · Türkçe
> L32: **Sources:** Claude Code · ChatGPT (Codex CLI + live plan limits) · GitHub Copilot · OpenRouter · Ollama · Gemini C

## 星数曲线

```mermaid
xychart-beta
    title "serefkaynak/AITokenBar 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-23 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1f5511582a58` · [字段定义](../../DATASET.md)*

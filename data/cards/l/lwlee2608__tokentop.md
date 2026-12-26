# lwlee2608/tokentop

⭐ 19 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lwlee2608/tokentop) · 个人维护

**面向开发者的终端仪表盘：实时监控各家 LLM API 用量**

Go 编写的终端仪表盘，实时监控 Claude Code、OpenAI Codex、OpenRouter 等服务的 API 用量。核心机制是带时间窗的限额进度条，将已用配额与窗口内已流逝时间对比（pace 判定），提示配额能否撑到重置点，可按 provider 关闭。凭据自动从 Claude Code 会话、Codex auth 文件或 OPENROUTER_API_KEY 环境变量读取；通过安装脚本、Homebrew 或源码构建分发到单二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内实时监控多 provider 的 API 用量
- pace 机制对比用量与时间流逝，预测限额是否撑到重置
- 自动从本地凭据文件/macOS Keychain 检测 Claude 与 Codex 凭据
- 安装脚本/Homebrew/源码三种安装途径，产出单二进制

## 适用场景

- 重度使用 Claude Code / Codex 时盯紧限额窗口
- 统一查看 OpenRouter 用量与信用余额
- 判断配额消耗节奏是否会提前触顶

## 场景标签

 · 领域:LLM 基础设施/用量监控

## 证据(README 行号)

> L9: A terminal dashboard for monitoring your API usage in real time. Supports Claude Code, OpenAI Codex, and OpenRouter.
> L56: - Providers — how Codex, OpenRouter, and Claude credentials are detected

## 星数曲线

```mermaid
xychart-beta
    title "lwlee2608/tokentop 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-27 18 → 2026-12-26 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `489c44631ae0` · [字段定义](../../DATASET.md)*

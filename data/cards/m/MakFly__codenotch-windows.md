# MakFly/codenotch-windows

⭐ 3 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/MakFly/codenotch-windows) · 个人维护

**Windows 桌面刘海挂件：集中显示各家 AI 编程订阅额度用量**

用 Rust 与 GPUI 编写的 Windows 原生应用，以屏幕边缘刘海或任务栏形式为每个 AI 订阅账户绘制一个用量圆环，显示配额窗口使用比例、重置时间与按当前速度的耗尽预测。凭据从本机已有 CLI/编辑器的登录文件只读获取，用量数据通过各服务商的 usage 接口读取；提供 Windows 通知、Telegram、Discord 告警，基于本地 transcripts 的 token/成本分析，以及可选的团队同步。无需安装器与运行时，两个可执行文件，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个账户一个用量圆环，含重置时间与按使用节奏的耗尽预测
- 凭据只读获取：读取各 CLI/编辑器本地登录文件，不写入或刷新他人凭据
- 支持 Claude、Codex、Grok、Cursor、GitHub Copilot、z.ai(GLM)、Qoder 等及自定义 JSON 端点
- 基于本地 Claude Code 与 Codex transcripts 的 token 与成本分析

## 适用场景

- 同时使用多个 AI 编程订阅时统一查看各配额余量
- 在额度耗尽前收到告警并预测重置前的可用量
- 按服务商、模型、项目统计 token 与等效 API 成本

## 场景标签

 · 领域:开发者工具/AI 配额监控

## 证据(README 行号)

> L13: CodeNotch draws one ring per AI subscription — Claude, Codex, Grok, Cursor, GitHub Copilot,
> L46: - **Notch** on the left, right, top or bottom edge of any monitor, one ring cell per account,
> L59: - **Analytics**: tokens and API-equivalent cost per provider, model, project, day and hour from

## 星数曲线

```mermaid
xychart-beta
    title "MakFly/codenotch-windows 星数(近 2 点)"
    x-axis ["2026-10-26", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-10-26 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `482117db3b05` · [字段定义](../../DATASET.md)*

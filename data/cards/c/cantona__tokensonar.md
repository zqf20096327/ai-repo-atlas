# cantona/tokensonar

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/cantona/tokensonar) · 个人维护

**在命令行与 GNOME 顶栏显示 Codex/Claude 用量限额的工具**

Rust 编写的 Linux 工具，将 Codex 与 Claude 的用量限额显示在 GNOME Shell 顶栏与命令行：按登录账户展示各用量窗口（5 小时、周、按模型周等）、重置时间与按当前速度的预测；自动检测提供方 CLI 的凭据目录，也可通过 tokensonar login 自行登录并可自动续期 token。另通过 X API 监听限额重置消息并以邮件/桌面通知推送。以 .deb 包、crates.io（cargo install）或源码方式安装，顶栏扩展需 GNOME Shell 47-51。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GNOME 顶栏按提供方与账户分表盘显示用量、重置倒计时与速度预测（80%/提前耗尽分级提示）
- 自动检测 ~/.codex、~/.claude 等凭据目录，支持多登录切换与 usage file 接入
- tokensonar usage --json 可脚本化调用；extension 只绘制并调用该命令
- 经 X API 监听重置消息，支持 sendmail/SMTP 邮件与桌面通知

## 适用场景

- 使用 Claude/Codex 编码代理时提前获知限额将耗尽
- 在 GNOME 桌面顶栏随时查看各账户用量与重置时间
- 通过脚本或 JSON 输出把用量数据接入自己的工作流
- 接收 X 上的限额重置公告邮件

## 场景标签

 · 领域:开发者工具/桌面工具

## 证据(README 行号)

> L12: Token Sonar puts your Codex and Claude usage in the GNOME top bar: how much
> L42: - **Usage, both providers.** `tokensonar usage` prints every signed-in Codex
> L131: A profile is one sign-in: a config directory of the provider's own CLI, an

## 星数曲线

```mermaid
xychart-beta
    title "cantona/tokensonar 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `9cb515f7dd24` · [字段定义](../../DATASET.md)*

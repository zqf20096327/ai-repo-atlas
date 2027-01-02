# sesori-ai/sesori_apps_monorepo

⭐ 149 · Dart · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/sesori-ai/sesori_apps_monorepo) · [官网](https://sesori.com) · 组织维护

**在一个聊天里调度本机多个 AI agent 的桌面/移动客户端**

Sesori 在用户自己的电脑上运行一组 AI agent：通过单一聊天创建 agent、分配任务并汇总到统一收件箱，支持定时任务、自动推进（每日限额）、pull request 跟踪与 MCP 服务器共享。底层运行在 Claude Code、Codex、OpenCode、Cursor 等 AI 编码工具上，手机与电脑经加密中继通信（X25519 密钥交换 + XChaCha20-Poly1305）。桌面版支持 macOS/Linux，服务器/无头环境用 Bridge CLI，手机端有 iOS/Android 应用。采用 FSL-1.1-ALv2 源码可用许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一收件箱汇总提问、待办与审批，可从手机或电脑回复
- 每个 agent 可绑定不同 AI 工具，切换时不丢失任务与技能
- 支持多个受支持的编码助手同时运行，并可代为安装
- 手机与电脑之间端到端加密（X25519 + XChaCha20-Poly1305）

## 适用场景

- 在手机上远程查看并推进本机 agent 的编码任务
- 把重复性开发工作设为定时任务自动执行
- 让多个 agent 分头处理任务并集中处理审批

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L95: Sesori and its agents run on your computer, on the AI tools you choose. The Bridge connects them to your phone. The
> L121: |Assistant|Install from the app|Integration|
> L136: Sesori and its agents run on any of these, and several can run at once on the same computer.

## 星数曲线

```mermaid
xychart-beta
    title "sesori-ai/sesori_apps_monorepo 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-09", "2026-12-18", "2026-12-25", "2027-01-02"]
    y-axis "stars" 144 --> 150
    line [145, 146, 147, 148, 149, 149]
```

2026-12-03 145 → 2027-01-02 149（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f1da9ae74c74` · [字段定义](../../DATASET.md)*

# warc0s/opencode-permission-reviewer

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/warc0s/opencode-permission-reviewer) · 个人维护

**为 OpenCode 的 ask 权限请求提供策略化 AI 审核的插件**

面向 OpenCode V1/V2 的社区插件：对每个 `ask` 权限请求，由一个无工具的模型后端读取请求内容、有界会话证据、用户意图与用户自控的租户策略，给出允许、带理由拒绝或上报人工三种决定。`allow`/`deny` 规则不经审核器；审核会话禁用全部工具与 MCP 服务器，远程命令以 SHA-256 存入 JSONL 审计记录；提供可选 TUI 覆盖层与 CLI 初始化命令。需 Bun ≥1.3.14、OpenCode 配置的模型或 Jev API key，且策略中需至少一条 `ask` 规则，否则插件不激活。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无工具审核：隔离会话中禁用全部工具，防止审核器自身执行操作
- 允许/带反馈拒绝/上报人工的三态决定，策略规则不进入审核器
- 每次审核生成 JSONL 审计记录，远程命令存为 SHA-256
- 支持任意已配置 provider/model 及 Jev System One 直连 API

## 适用场景

- 减少 OpenCode 代理每个 ask 请求的人工按键确认
- 按团队安全策略自动放行常规命令、拦截高危操作
- 需要可审计的代理权限决定记录时留存 JSONL 日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: > **A tool-free AI reviewer for every `ask` permission.** It reads the request,
> L20: OpenCode pauses on **every** `ask` permission and waits for a keystroke — even
> L22: dedicated, tool-free model backend reads the pending request, bounded

## 星数曲线

```mermaid
xychart-beta
    title "warc0s/opencode-permission-reviewer 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 26 --> 33
    line [27, 28, 29, 30, 31, 32, 32]
```

2026-12-04 27 → 2027-01-02 32（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `51382a4be8aa` · [字段定义](../../DATASET.md)*

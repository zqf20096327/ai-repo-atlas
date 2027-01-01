# PerryLink/dsh-permission-rules

⭐ 141 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**给 DeepSeek Harness 加声明式 allow/deny/ask 权限规则的插件**

以 DSH 插件形式提供的权限中间件：在 tools/pre-execute waterfall 上为每次 Agent 工具调用前置有序的 YAML 规则链，按工具名、参数（glob/regex）、工作区路径三态裁决（allow/deny/ask），deny 经 ctx.tools.guard() 单调生效不可绕过；另内置本地 HTTP/CONNECT 代理管束 shell 子进程出站流量，支持热重载、逐工具配额与审计 JSONL。零上下文膨胀：不注册额外工具、不注入提示词、无模型调用开销。需 Node 24/26 与 DSH >=0.3.0-rc.4，通过 dsh plugin 命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 有序 allow/deny/ask 规则链，首匹配裁决，deny 单调生效不可被更早插件绕过
- 内置本地 HTTP/CONNECT 代理拦截 shell 子进程出站流量（whitelist/deny-all 等模式）
- shell argv 命令分解与 $(...)/反引号命令替换的反混淆检测
- Chokidar 热重载、逐工具配额与 JSONL 审计账本

## 适用场景

- 约束 Agent 执行 bash 命令的范围，拦截危险命令与敏感路径访问
- 限制 Agent 的网络外联域名白名单
- 从 Claude Code settings.json 迁移现有权限规则
- 试运行（enforce: false）先审计命中再上线策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **面向 DeepSeek Harness 的声明式权限规则与进程级网络策略中间件**
> L15: 靠系统提示词约束 Agent“不要乱执行命令、不要外联陌生域名”既不可靠也无法审计。`dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 YAML
> L25: 1. **工具调用通道**：每次调用经 `tools/pre-execute` 进入有序规则链（首匹配胜出），结合 `tools` / `agents` / `params` / `paths` / `effects` / `pr

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-28", "2027-01-01"]
    y-axis "stars" 136 --> 149
    line [145, 144, 145, 147, 148, 138, 137, 139, 140, 141, 141]
```

2026-12-02 145 → 2027-01-01 141（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `49871547d1fc` · [字段定义](../../DATASET.md)*

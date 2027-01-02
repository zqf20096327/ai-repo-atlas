# PerryLink/dsh-permission-rules

⭐ 142 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/PerryLink/dsh-permission-rules) · [官网](https://www.npmjs.com/package/dsh-permission-rules) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供 Agent 工具调用的声明式权限规则插件**

以 DSH 插件形式在 tools/pre-execute waterfall 上为每次 Agent 工具调用前置有序 YAML allow/deny/ask 规则链，按工具名、参数（glob/正则）、工作区路径与效果多维匹配裁决；内置不可覆盖的高危命令基线、单调拒绝 guard()、shell 反混淆解析与本地 HTTP/CONNECT 代理管束子进程出站流量；支持热重载、逐工具配额、/rules test 离线试跑与审计流水。面向 DeepSeek Harness 用户，用于约束与审计 Agent 行为，要求 Node 24+/26+ 与特定 DSH 版本区间。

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

- 有序 allow/deny/ask 三态规则链，deny 经 ctx.tools.guard() 单调阻断
- 内置本地 HTTP/CONNECT 代理拦截 shell 子进程出站流量，含环回短路
- shell argv 命令分解与 $(...)/反引号命令替换的反混淆检测
- /rules test 离线试跑与不可变审计流水，支持导入 Claude Code settings.json

## 适用场景

- 限制 Agent 能执行哪些 shell 命令与可访问的工作区路径
- 管控 Agent 子进程的出站网络域名白名单
- 对每次工具调用留下可审计的裁决记录
- 从 Claude Code 的权限设置迁移规则到 DSH

## 场景标签

 · 领域:Agent 工具链/安全治理

## 证据(README 行号)

> L3: **面向 DeepSeek Harness 的声明式权限规则与进程级网络策略中间件**
> L24: 靠系统提示词约束 Agent“不要乱执行命令、不要外联陌生域名”既不可靠也无法审计。`dsh-permission-rules` 在 `tools/pre-execute` waterfall 上为每次工具调用前置有序的 YAML
> L34: 1. **工具调用通道**：每次调用经 `tools/pre-execute` 进入有序规则链（首匹配胜出），结合 `tools` / `agents` / `params` / `paths` / `effects` / `pr

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-permission-rules 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-28", "2027-01-02"]
    y-axis "stars" 136 --> 149
    line [144, 145, 147, 148, 138, 137, 139, 140, 141, 141]
```

2026-12-03 144 → 2027-01-02 141（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5269abb9aa28` · [字段定义](../../DATASET.md)*

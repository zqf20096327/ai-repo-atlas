# Keutonim/VulnDog

⭐ 53 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Keutonim/VulnDog) · 个人维护

**给漏洞猎手用的被动本地代理：标记值得深挖的可疑请求**

运行在本机的被动观察代理：用户把浏览器/扫描器流量路由经它，它将每个请求与 456k 条离线 CVE/CWE/exploit 记录库做规则加本地嵌入的混合匹配，输出 advisory 候选清单（highlights.jsonl/md），自身从不向目标发请求。仅支持纯 HTTP 请求级检查，CONNECT 隧道只看元数据；嵌入匹配依赖本地 Ollama 且无降级回退。零运行时依赖、stdlib Python、默认全离线，提供 MCP 服务器供 AI agent 查询匹配结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 离线知识库 456,460 条 CVE/CWE/exploit 记录，混合规则+本地嵌入匹配
- 被动观察：不发送任何目标请求，输出仅为 advisory 候选
- MCP 服务器暴露 vuln_query/highlights/run_status 工具供 AI agent 使用
- 内置 SSRF 防线、持久化前脱敏、非回环绑定需凭证

## 适用场景

- 漏洞赏金挖掘时过滤值得人工深挖的请求
- 渗透测试中让 AI agent 依匹配结果定向 fuzz 而非盲测
- 仅限授权目标的被动流量监控

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L72: |7|**MCP server**|first-class consumers are AI agents: stdio JSON-RPC MCP server exposing `vuln_query`, `highlights
> L50: - **No cloud LLM calls, ever.** The only model service is a local Ollama

## 星数曲线

```mermaid
xychart-beta
    title "Keutonim/VulnDog 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4 --> 57
    line [8, 12, 25, 37, 41, 42, 44, 45, 46, 48, 49, 50, 51, 52, 53, 53]
```

2026-11-26 8 → 2026-12-23 53（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b92bcf0f3987` · [字段定义](../../DATASET.md)*

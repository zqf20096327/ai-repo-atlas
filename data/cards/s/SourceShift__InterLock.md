# SourceShift/InterLock

⭐ 18 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/SourceShift/InterLock) · [官网](https://interlock.sourceshift.ai/) · 个人维护

**AI Agent 工具调用在进程内拦截的防护库**

在 Agent 自身进程内检查每次工具、MCP 与模型调用，在执行前给出允许、阻止、改写或升级人工审批四种裁决；同时检查工具返回结果中的注入内容。提供 126 个内置检测器、声明式策略文件、逐租户策略作用域、带签名链的审计日志、子进程沙箱与本地 Web 控制台。纯 Python、无运行时依赖、离线可用，通过钩子接入 Claude Code/Codex/Cursor 等编码代理。README 自述处于 Alpha 阶段，尚未发布到 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种裁决：允许、阻止、改写、升级人工审批
- 126 个内置检测器覆盖提示注入、注入类攻击、PII 脱敏、SSRF、出网等
- 检查工具返回结果中的注入指令（tool_result_injection）
- 通过钩子保护 Claude Code、Codex、Cursor 的工具调用

## 适用场景

- 阻止 Agent 执行危险命令或向陌生主机外发数据
- 对工具返回内容做注入检测后再交给 Agent
- 对敏感调用（如金额上限、密钥脱敏）自动改写而非一刀切阻止
- 为多租户 Agent 系统配置层级化策略与审计日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: interlock checks every tool call your agent makes, inside the agent's own
> L59: - **One policy everywhere.** The same rules guard decorated functions, MCP
> L261: **Alpha (v0.0.1).** The core API is stable and covered by about 4,900 tests. Not

## 星数曲线

```mermaid
xychart-beta
    title "SourceShift/InterLock 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c013a9560df0` · [字段定义](../../DATASET.md)*

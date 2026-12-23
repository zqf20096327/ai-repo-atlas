# Cygnux-Labs/Tracekit

⭐ 1,010 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Cygnux-Labs/Tracekit) · [官网](https://cygnuxlabs.com/tracekit) · 组织维护

**给 AI agent 的工具调用加签名审计与审批门的安全工具**

Tracekit 位于 agent 的工具调用路径上：每次工具调用先经策略门判定（允许/拒绝/转人工审批），随后由 agent 不可访问的独立签名进程将调用、决策与结果写入哈希链式只追加日志。每次运行导出为 .tkb 文件，任何人可离线验证，篡改会指向具体被改记录。以 Python/TypeScript SDK、CLI 与 GitHub Action 形式提供，MIT 许可，自称兼容 43 个 agent 与框架，稳定支持包括 Claude Code、LangChain/LangGraph、MCP 等在内的部分集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工具调用前置策略门：允许/拒绝/绑定精确参数的一次性人工审批
- 独立签名进程写入哈希链日志，agent 无法篡改，丢失事件记为签名空隙
- .tkb 文件可离线验证（含浏览器页面），输出 VERIFIED 或定位篡改点
- 提供 Python/TypeScript/Go 验证器与 GitHub Action/JUnit 输出

## 适用场景

- 让编码 agent 自主操作后审计它实际执行过的命令与文件改动
- agent 接入生产数据库/邮件/支付前拦截危险调用
- 向企业客户交付可自行离线核验的 agent 运行记录
- 审计与合规场景对照 EU AI Act、ISO/IEC 42001 等框架

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Tracekit checks each tool call your agent makes before it runs, and risky calls wait for a person to approve them.
> L40: |**Stop**|Checks every tool call *before it runs*: allow, deny, or hold it for a person. An approval covers exactly
> L155:  Works with Claude Code, Codex CLI, Cursor and Gemini CLI; the Python and TypeScript SDKs; the OpenAI Agents SDK, 

## 星数曲线

```mermaid
xychart-beta
    title "Cygnux-Labs/Tracekit 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 819 --> 1041
    line [841, 837, 914, 917, 921, 932, 977, 983, 1020, 1023, 1022, 1019, 1018, 1014, 1016, 1015, 1014, 1013, 1014, 1011, 1012, 1013, 1012, 1011, 1010, 1010]
```

2026-11-24 841 → 2026-12-23 1,010（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `f7bc3d63cf47` · [字段定义](../../DATASET.md)*

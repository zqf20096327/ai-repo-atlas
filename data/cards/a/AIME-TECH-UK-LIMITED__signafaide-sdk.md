# AIME-TECH-UK-LIMITED/signafaide-sdk

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/AIME-TECH-UK-LIMITED/signafaide-sdk) · [官网](https://signafaide.co.uk) · 组织维护

**为 AI agent 高风险工具调用提供独立裁决与可离线验证签名的 SDK**

在 agent 工具调用执行前插入检查层：调用以 agent 自有密钥签名并在本机成链，独立 witness 按发布规则允许或阻止支付、删除、发消息、执行命令等高风险调用。记录以内容哈希（加盐）发送，不上传输入输出内容；无 API key 时本地签名与验证即可工作，阻止调用需 witness 或免费沙箱。提供 Python/TypeScript SDK 与 CLI、MCP 服务器、LangChain 中间件、OpenTelemetry span processor，以及独立的 Rust/npm 验证器供审计者离线核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次工具调用签名成链，支持审计者离线验证（spec 12 项检查）
- 独立 witness 在调用运行前允许或阻止高风险操作
- 本地优先：无 API key 时记录在 .signafaide/ 内，不上传内容
- 覆盖 MCP 网关、OpenTelemetry 追踪与 LangChain 中间件三种记录途径

## 适用场景

- 为能支付、删除数据或执行命令的 agent 工具加执行前防护
- 给审计方提供可离线核验的 agent 操作证明链接
- 在 CI 中用 check --ci 演练哪些调用会被阻止

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: signafAIde checks each risky AI agent tool call before it runs, and proves what your agents did.
> L12: - **Protect:** an independent witness allows or blocks risky calls (pay, delete, send, run a command, push code) un
> L37: |`python-langchain/`|`langchain-signafaide`: a LangChain agent middleware that records every tool call the agent ma

## 星数曲线

```mermaid
xychart-beta
    title "AIME-TECH-UK-LIMITED/signafaide-sdk 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `60aa6bec0e5d` · [字段定义](../../DATASET.md)*

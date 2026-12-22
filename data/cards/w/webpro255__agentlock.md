# webpro255/agentlock

⭐ 19 · Python · AGPL-3.0 · 推送 2026-10-29 · [GitHub](https://github.com/webpro255/agentlock) · [官网](https://agentlock.dev) · 个人维护

**给 LLM agent 工具调用做动作前授权的安全库**

以参考实现形式提供的 LLM agent 工具调用动作前授权层：按来源权威级（用户/系统派生/不可信）记录进入上下文的每条内容，据此对后果性写入做默认拒绝门控；提供参数血缘追踪、回合末延迟提交、按动作类别的选择性门控（v1.4）与 Ed25519 签名回执（可选 extra）。作者在 AgentDojo 基准上以防御有效 ASR 报告结果，并明确列出产品不覆盖的攻击类型（纯文本说服、读取类目标等）。以 PyPI 包分发，支持 autogen/mcp/fastapi/flask 集成扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于来源而非内容的会话写入门控，默认拒绝后果性写入
- 参数血缘追踪：可追溯至不可信内容的参数值被拒绝
- audit_action_classes() 按自身流量审计工具的动作类声明
- v1.4 选择性门控在 AgentDojo travel 上报告恢复 79% 良性上限效用

## 适用场景

- 为调用外部工具的 LLM agent 增加间接提示注入防护
- 部署前用 audit_action_classes() 评估门控对自身工作流的效用代价
- 对后果性操作生成签名回执与审计日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L16: Pre-action authorization for LLM agent tool calls. The gate decides from
> L118: pip install agentlock
> L124: pip install "agentlock[autogen]"     # also: mcp, fastapi, flask

## 星数曲线

```mermaid
xychart-beta
    title "webpro255/agentlock 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7f829edb5508` · [字段定义](../../DATASET.md)*

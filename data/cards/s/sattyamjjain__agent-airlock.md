# sattyamjjain/agent-airlock

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**给 AI agent 工具调用加参数校验与安全防护的 Python 库**

以装饰器形式在进程内检查 AI agent 的每次工具调用：Pydantic V2 严格模式校验参数、剥离未声明的幽灵参数，拒绝时返回带 fix_hints 的结构化错误供模型重试。内置 RBAC、速率限制、文件路径校验、网络出口控制、PII 掩蔽、审计日志及 MCP 相关 CVE 防护等层级，另有不可逆动作审批（人工确认、审批台账、EffectGuard 防重复执行）。支持 19 个框架的适配器模块，Python 3.11+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个装饰器接入：严格模式校验、幽灵参数剥离、带 fix_hints 的自愈重试
- 分层防护：验证/授权/隔离/脱敏/MCP CVE 防护
- 沙箱执行支持 E2B、Docker、Modal 与本地后端
- 为 19 个框架提供 23 个适配器模块（LangChain、OpenAI Agents SDK、Anthropic 等）

## 适用场景

- 拦截模型发送的错误类型或伪造参数的工具调用
- 为 MCP server 防护 shell/安装器参数注入与已知 CVE
- 对高风险工具调用加入人工审批与防重复执行保障
- 对工具输出做 PII/密钥掩蔽并留存审计日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ### An in-process contract layer for AI agent tool calls
> L44: @Airlock()
> L198: **Adapter-shipped (23)** modules for 19 frameworks: LangChain (`integrations/langchain.py`),

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 17 --> 26
    line [18, 19, 20, 21, 23, 24, 25, 25]
```

2026-11-22 18 → 2026-12-21 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e4629d868258` · [字段定义](../../DATASET.md)*

# sattyamjjain/agent-airlock

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**为 AI agent 工具调用提供进程内参数校验与安全防护的 Python 库**

以单个装饰器形式嵌入 agent 工具调用边界的契约层：用 Pydantic V2 严格模式校验参数、剥离签名外参数（ghost-argument）、返回带修复提示的结构化错误以支持模型重试。默认开启校验、输出脱敏、审计日志与启动钩子检查，可选 RBAC、速率限制、文件系统/网络出口控制、E2B 等沙箱执行、PII 掩码、MCP CVE 防护。进程内运行，非代理或网关。要求 Python 3.11+，Apache 2.0 许可，为 19 个框架提供 23 个适配模块。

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

- Pydantic V2 严格模式校验 + 签名外参数剥离 + fix_hints 自愈重试
- RBAC、速率限制、成本预算、人工审批与 EffectGuard 幂等控制
- 文件系统/网络出口校验与 E2B/Docker/Modal 沙箱执行
- 针对 MCP stdio 注入、OAuth、SSRF 等 CVE 的按条防护

## 适用场景

- 拦截 LLM 发来的类型错误或凭空构造的工具参数
- 为 MCP 服务器和 agent 框架的工具调用加安全闸门
- 对敏感工具调用要求人工审批或限制执行次数
- 对工具输出做 PII 与密钥掩码后返回给模型

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ### An in-process contract layer for AI agent tool calls
> L70: |**Isolate**|Filesystem path validation · network egress control (host and path-prefix allowlists) · sandboxed exec
> L199: **Adapter-shipped (23)** modules for 19 frameworks: LangChain (`integrations/langchain.py`),

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 17 --> 26
    line [18, 19, 20, 21, 23, 24, 25, 25]
```

2026-11-21 18 → 2026-12-20 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5a0271ce65c2` · [字段定义](../../DATASET.md)*

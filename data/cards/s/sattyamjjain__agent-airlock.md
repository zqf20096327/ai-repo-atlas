# sattyamjjain/agent-airlock

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/sattyamjjain/agent-airlock) · [官网](https://airlock.sattyamjjain.in) · 个人维护

**AI agent 工具调用的入进程校验与安全层，供开发者使用**

以 Python 装饰器形式在工具执行前检查 AI agent 的每次工具调用：Pydantic V2 严格模式参数校验、剥离签名外的幽灵参数、返回带 fix_hints 的结构化错误供模型重试。默认开启校验、输出脱敏、审计日志与启动钩子检查，RBAC、限流、路径与网络出口校验、MCP CVE 防护等可选。Python 3.11+，Apache 2.0 许可，PyPI 分发，含 23 个适配器模块支持 19 个 agent 框架。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Pydantic V2 严格模式参数校验与幽灵参数剥离
- 被拦截调用返回带 fix_hints 的结构化错误，模型可据此重试
- 提供文件路径校验、网络出口控制、E2B/Docker/Modal 沙箱执行
- 内置针对 stdio 注入、DNS rebinding、SSRF 等 MCP CVE 的防护

## 适用场景

- 给 Python agent 工具函数加调用前校验与审计
- 保护 MCP server 免受参数注入类 CVE
- 对不可逆操作加入人工审批与单次执行守卫

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Strict argument validation, ghost-argument stripping, and self-healing retries — one decorator, any agent or MCP s
> L39: pip install "agent-airlock>=0.10.3"
> L199: **Adapter-shipped (23)** modules for 19 frameworks: LangChain (`integrations/langchain.py`),

## 星数曲线

```mermaid
xychart-beta
    title "sattyamjjain/agent-airlock 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-27"]
    y-axis "stars" 17 --> 28
    line [18, 19, 20, 21, 23, 24, 25, 27, 27]
```

2026-11-28 18 → 2026-12-27 27（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `94d6f670f596` · [字段定义](../../DATASET.md)*

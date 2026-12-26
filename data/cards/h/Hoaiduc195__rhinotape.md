# Hoaiduc195/rhinotape

⭐ 9 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Hoaiduc195/rhinotape) · [官网](https://pypi.org/project/rhinotape/) · 个人维护

**LLM HTTP/SSE 调用的录制回放与断言测试工具包**

面向 Python 开发者的 LLM 应用测试工具：录制应用对 LLM API 的 HTTP/SSE 调用为加密磁带文件，在 CI 中离线回放并断言，实现零 API 支出的确定性测试。拦截层覆盖 httpx/requests/aiohttp 及本地反向代理，可包装任意语言的测试命令；内置密钥与 PII 自动脱敏、27+ 断言（token 数、美元成本、工具调用序列）、故障注入与 HTML 追踪查看器。核心依赖仅 httpx，pytest 非必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录制/回放/离线合成模式，CI 中零 API 支出
- 自动脱敏 API key、查询参数与 PII，含 pre-commit 校验钩子
- 27+ 内置断言：token 数、USD 成本、工具调用序列、流式 SLA
- 零代码 CLI 包装任意语言/框架的测试运行器

## 适用场景

- 让 AI agent 的 CI 测试离线回放，不调真实 API
- 断言 LLM 调用的成本与 token 预算上限
- 对 LLM 客户端做故障注入与红队模糊测试
- 提交磁带文件前拦截 API key 或 PII 泄漏

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Deterministic record, replay, and assertion toolkit for LLM HTTP & SSE calls — in Python, `pytest`, and any langua
> L100: |**OpenAI / Anthropic / Gemini / LangChain / LlamaIndex / PydanticAI**|Auto-intercepts `httpx` or inject via `make

## 星数曲线

```mermaid
xychart-beta
    title "Hoaiduc195/rhinotape 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 7, 8, 9, 9]
```

2026-11-30 3 → 2026-12-26 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `806b69504c5b` · [字段定义](../../DATASET.md)*

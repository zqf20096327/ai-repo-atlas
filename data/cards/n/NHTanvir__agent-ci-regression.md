# NHTanvir/agent-ci-regression

⭐ 13 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/NHTanvir/agent-ci-regression) · 个人维护

**把 AI agent 运行录制成回放的 pytest CI 回归测试插件**

Python pytest 插件，用于将 AI agent 的运行轨迹转为离线 CI 回归测试：首次用真实 API key 录制 LLM 与工具调用，之后在 CI 中从本地文件离线回放并断言轨迹与输出未回归。拦截 HTTP 层，兼容 OpenAI/Anthropic 官方 Python SDK 及基于 httpx 的客户端；内置敏感信息脱敏（密钥、PII、卡号），脱敏失败即中止录制；CI 环境默认禁止录制以防花费；支持从 OTLP 生产 trace 导入为测试用例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 录制/回放机制：LLM 与工具调用存为 jsonl cassette，CI 离线回放
- HTTP 层拦截，支持 OpenAI/Anthropic SDK 的同步、异步与流式
- 自动脱敏 Authorization 头、API key、PII、卡号，另有 check-cassettes 复检
- verify 命令在 base/HEAD 两个 commit 上判定回归（failToPass）

## 适用场景

- 在 CI 中无 API key 地回归测试 AI agent 的轨迹与输出
- 把生产环境的 trace 转为回归测试用例
- 审查 agent 改动时在 PR 中检查录制文件是否有敏感信息

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # agent-ci-regression: regression tests for AI agents with recorded LLM and tool calls in pytest
> L23: It intercepts the HTTP layer, so it works with the official OpenAI and Anthropic Python SDKs (sync, async and strea

## 星数曲线

```mermaid
xychart-beta
    title "NHTanvir/agent-ci-regression 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 14
    line [3, 6, 7, 13, 13]
```

2026-12-21 3 → 2026-12-31 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8736f15cc5ac` · [字段定义](../../DATASET.md)*

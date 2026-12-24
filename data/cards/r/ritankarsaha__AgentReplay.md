# ritankarsaha/AgentReplay

⭐ 124 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ritankarsaha/AgentReplay) · [官网](https://agentreplay.space) · 个人维护

**为 AI Agent 提供工具调用确定性回放并生成回归测试**

AgentReplay 记录 Agent 的每次 LLM 调用与工具调用，在本地以零真实 API 调用方式确定性地重放失败运行，并一键生成带录制工具响应 fixture 的 pytest 回归测试，通过 GitHub Action 在每个 PR 上运行、阻断回归合并。失败运行按 MAST 分类法分类并在仪表板标出问题片段。以 Python SDK+CLI 形式分发（Apache-2.0），托管 ingest 服务与仪表板为 source-available；支持客户端字段级脱敏。仅支持 Python，流式响应按占位符记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次 init() 补丁 Anthropic/OpenAI（及 OpenAI 兼容）客户端，记录 LLM 与工具调用
- 零真实 API 调用的确定性重放，与录制不一致时输出 diff
- 一键生成 pytest 回归测试并经 GitHub Action 阻断回归合并
- 基于 MAST 失败分类法的诊断与仪表板定位

## 适用场景

- 生产环境 Agent 失败后本地复现并定位问题
- 为 Agent 建立回归测试并接入 CI 门禁
- 审计 Agent 调用链中的敏感数据并在客户端脱敏

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **The flight recorder for AI agents.** When an agent fails in production, you
> L12: - **Record** - one `agentreplay.init()` call patches the Anthropic and OpenAI
> L49: |`agentreplay/`|Python SDK + CLI (recorder, replay engine, test generator, regression runner)|Apache-2.0|

## 星数曲线

```mermaid
xychart-beta
    title "ritankarsaha/AgentReplay 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 54 --> 130
    line [60, 120, 124, 124]
```

2026-12-18 60 → 2026-12-24 124（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cc1a5de4002e` · [字段定义](../../DATASET.md)*

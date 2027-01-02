# ajayvnkt/agent-vcr

⭐ 15 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ajayvnkt/agent-vcr) · [官网](https://www.npmjs.com/package/agent-vcr) · 个人维护

**为 LLM agent 工具调用录制/回放快照的 Node.js 测试库**

将 HTTP 录制回放（VCR）思路应用到工具调用序列：录制一次 agent 的工具调用轨迹作为 golden trace 提交到 git，CI 中离线确定性回放，序列漂移即构建失败。提供 npm 库、CLI（record/init/check/init-check）、四层可靠性套件（策略断言、多路径变体、多轮场景、门控 LLM judge）与 assertTrace/matchVariants/runSuite 等 API，check 可读取 OpenTelemetry spans，无 judge 配置时零模型成本。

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

- golden trace 录制 + CI 离线确定性回放，无 API key 也能跑
- 四层断言体系：policy 断言、多路径变体、多轮场景、仅对已通过项启用的 LLM judge
- requireStable 门控可拒绝 6/6 通过但行为双峰的运行
- 提供 OpenAI/Anthropic/Vercel AI/LangChain 适配器与 OpenTelemetry spans 读取

## 适用场景

- 防止改 prompt 后 agent 工具调用序列悄悄回归
- 在 CI 中以零模型成本运行 agent 测试套件
- 用 check 命令对已有 OpenTelemetry 轨迹做策略门控
- 给 PR 输出 markdown 格式的可靠性报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  Test what your AI agent actually does. Record tool calls, replay traces offline, and catch missing checks, wrong ar
> L46: Agent VCR fixes this. It's **VCR for your tool calls** — the same idea as HTTP cassette recording, applied to `tool

## 星数曲线

```mermaid
xychart-beta
    title "ajayvnkt/agent-vcr 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c8214f8ee427` · [字段定义](../../DATASET.md)*

# voicetestdev/voicetest

⭐ 42 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/voicetestdev/voicetest) · [官网](https://voicetest.dev) · 组织维护

**语音 Agent 的自动化测试工具：模拟对话并用 LLM 评分**

面向语音 Agent 工作流的开源测试工具：以 LLM 扮演用户与被测 Agent 自动对话，再由 LLM judge 对结果打分；支持从 Retell、VAPI、Bland、Telnyx、LiveKit 等平台格式导入，经由统一的 AgentGraph 中间表示在格式间互转；带 LLM 驱动的提示修复循环用于诊断失败用例。提供 CLI、Web UI、REST API 与 GitHub Actions 集成。模型层兼容 LiteLLM，需配置相应 API key 才能运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 模拟用户对话 + LLM judge 自动评分
- 统一 AgentGraph 中间表示实现多平台格式互转导入导出
- LLM 驱动的失败诊断与提示自动修复循环
- CLI、Web UI、REST API 与 CI/CD 多种运行方式

## 适用场景

- 为 Retell/VAPI 等平台上的语音 Agent 建立回归测试
- 在 CI 中自动跑对话测试避免上线回归
- 把一个平台的 Agent 配置迁移导出到另一平台
- 用 Web UI 观看实时对话转录并排查失败用例

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Open-source test harness for voice agent workflows.
> L7: - **Simulate conversations** — LLM-powered users talk to your agent, LLM judges score the results

## 星数曲线

```mermaid
xychart-beta
    title "voicetestdev/voicetest 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-12-04 41 → 2027-01-02 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `faf10cb2e651` · [字段定义](../../DATASET.md)*

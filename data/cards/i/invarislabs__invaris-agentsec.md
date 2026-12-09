# invarislabs/invaris-agentsec

⭐ 32 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/invarislabs/invaris-agentsec) · [官网](https://pypi.org/project/invaris-agentsec/) · 组织维护

**面向 AI agent 的对抗性安全测试框架与 CI 回归工具**

开源测试框架，对自主 AI agent 运行有状态的对抗性场景：直接/间接 prompt injection、未授权工具调用、工具输出与 MCP 服务投毒、内存投毒、成本/循环滥用、身份与会话混淆、多 agent 委派越权等，覆盖完整执行轨迹并映射到 OWASP Agentic Top 10。被测 agent 需暴露 HTTP 端点或 MCP 工具接口；结果输出 json/html/markdown/sarif 报告，带可复现 seed、replay、dashboard 与退出码集成 CI。面向开发 agent 的工程师。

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

- 35+ 场景的有状态对抗测试，判定 findings/passed/inconclusive/error 且不以 inconclusive 计为通过
- 报告映射 OWASP Agentic Top 10（ASI01–ASI10），支持 SARIF 接入 GitHub Code Scanning
- agentsec test/replay/compare/dashboard 提供可复现回归、报告对比与本地只读看板
- 附带漏洞演示 agent 与 --safe 加固变体，可零安装 Playground/Colab 体验

## 适用场景

- agent 上线前对 prompt injection 与工具滥用做安全回归
- 在 PR/CI 中自动检测 agent 行为回归与越权动作
- 用漏洞演示 agent 学习 agent 攻击面与加固方法
- 对 RAG、邮件、浏览器类 agent 做领域化攻击包测试

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L33: Invaris AgentSec is an open-source testing framework for finding unsafe, unauthorized, and unreliable agent behavio
> L97: - **Framework independence:** AgentSec works across models, agent frameworks, MCP servers, and custom APIs.
> L98: - **CI-first:** Security regressions are detectable automatically on every pull request.

## 星数曲线

```mermaid
xychart-beta
    title "invarislabs/invaris-agentsec 星数(近 9 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-04", "2026-12-09"]
    y-axis "stars" 22 --> 33
    line [23, 24, 26, 25, 27, 28, 29, 30, 32]
```

2026-11-10 23 → 2026-12-09 32（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `43cfa3f4c149` · [字段定义](../../DATASET.md)*

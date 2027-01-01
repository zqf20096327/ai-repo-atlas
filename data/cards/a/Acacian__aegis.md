# Acacian/aegis

⭐ 20 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Acacian/aegis) · [官网](https://acacian.github.io/aegis/) · 个人维护

**为 AI agent 提供 LLM 防护与治理的 Python 库**

以 auto_instrument() 一行代码接入 12 种 agent 框架（LangChain、CrewAI、OpenAI、LiteLLM、Google ADK、MCP 等）的治理运行时：通过原生 hook 或 monkey-patch 自动埋点，提供 prompt 注入拦截、PII 检测、prompt 泄漏与毒性检测等确定性 regex 防护栏（无 LLM 调用），以及 YAML 声明式策略、信任委托链、Mkle 审计链与 Ed25519 签名日志。另含 aegis scan 预发布扫描、策略 CI/CD 测试、审计命令与多 agent 治理服务器。面向需要在生产环境对 agent 调用做安全与合规治理的开发者/企业。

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

- auto_instrument() 自动检测已装框架并埋点，无需修改 agent 代码
- 确定性 regex 防护栏：注入 13 类 109 模式 9 语言、PII 13 类，冷启动 2.65ms
- 防篡改 Merkle 审计链 + Ed25519 签名，映射 EU AI Act / NIST AI RMF / SOC2
- 策略 CI/CD：aegis plan/test、GitHub Action 集成、scan 支持 SARIF 输出

## 适用场景

- 给 LangChain/CrewAI 等 agent 调用统一加注注入拦截与 PII 脱敏
- 上线前扫描代码找出未受治理的 AI 调用并在 PR 时拦截
- 为多 agent 部署搭建集中式策略、审计与合规证据链
- 在 CI 中对策略变更做回归测试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  The governance layer for AI agents. One API, 12 frameworks, every governance primitive.
> L39: |**2. Adapters**|Auto-instrument any framework through its own hooks|LangChain callbacks, CrewAI `BeforeToolCallHoo
> L45: aegis.auto_instrument()    # 12 frameworks governed. No other code changes.

## 星数曲线

```mermaid
xychart-beta
    title "Acacian/aegis 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-02 18 → 2027-01-01 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ca629e728a02` · [字段定义](../../DATASET.md)*

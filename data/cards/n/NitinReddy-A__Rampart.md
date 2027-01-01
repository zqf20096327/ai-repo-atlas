# NitinReddy-A/Rampart

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/NitinReddy-A/Rampart) · [官网](https://rampart.dpdns.org) · 个人维护

**自托管 AppSec 代理：证明并可复现 Web/API 漏洞**

面向 Web 应用、API 与 LLM 端点的开源安全测试代理，以证据为先：候选命中须由独立确定性 oracle（负控制+两次复现）证实后才成为 finding，无法证实的候选被列出并丢弃。流程由 scope 契约→范围→风险→策略→审计的准入管线约束，每条请求经过单一准入检查点并写入防篡改审计日志。零运行时依赖（纯标准库 Python），默认无需 LLM、可离线确定性运行，可选接入 Claude Code/OpenAI 兼容端点/Ollama 作为推理建议；提供 CLI、Python SDK、MCP server 与 GitHub Action 入口，findings 映射 8 个合规框架。仅限授权测试，无有效 scope 契约不会发送请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立 oracle 验证：probe+负控制+两次复现才确认 finding，未证实候选列出并丢弃
- 每请求单一准入检查点：scope、resolved-IP 白名单、风险层级、预算、审计，fail-closed
- 默认零 LLM、零运行时依赖、离线确定性运行；可选 LLM 推理（Claude Code/OpenAI 兼容/Ollama）
- 覆盖 15 类 oracle 验证的运行时检查及 LLM 应用、IaC、SCA、gRPC 等区域

## 适用场景

- 在 CI 中作为安全门禁，只报告可复现的漏洞
- AppSec 团队获取带复现请求与合规映射的证据报告
- 渗透测试中自动化并审计重复性检查
- 对 LLM 应用做 OWASP LLM Top 10 探测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L45: Runs on your machine or in your CI · **zero runtime dependencies** (pure standard-library Python) · **no LLM requir
> L116: |**3**|**Hypothesize**|For every endpoint and parameter it proposes the attack classes that could apply. Determini
> L184: |**LLM apps**|OWASP LLM Top 10 probes for 4 of the risk categories: LLM01 prompt injection + jailbreak, LLM05 impr

## 星数曲线

```mermaid
xychart-beta
    title "NitinReddy-A/Rampart 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-02 16 → 2027-01-01 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cee1a470a700` · [字段定义](../../DATASET.md)*

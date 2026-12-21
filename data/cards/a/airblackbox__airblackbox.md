# airblackbox/airblackbox

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/airblackbox/airblackbox) · [官网](https://airblackbox.ai) · 组织维护

**AI Agent 行为审计基础设施：记录、扫描合规、策略执行**

为自主 AI Agent 提供可被第三方验证的行为证据链：通过 Python SDK、TypeScript 包与多框架信任层记录 agent 动作，输出 Ed25519 签名、外部时间戳机构会签的 .air-evidence 文件，可在浏览器本地验证。`air-blackbox comply` 扫描六种语言的代码库，输出针对 EU AI Act（第 9-15 条）、GDPR 及美国州 AI 法案的缺口报告。网关代理 OpenAI/Anthropic API 为每次模型调用生成审计记录。声明 1.18.0 为最终版本，后续不再公开开发，Apache 2.0 许可。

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

- 七框架信任层记录 agent 动作，证据链签名并可外部时间戳会签
- comply 扫描器覆盖 EU AI Act/GDPR/美国州法，支持六种语言同一判定
- 本地网关代理每次模型调用，开销约 3 ms/次
- pqc 扩展支持 ML-DSA-65 后量子签名

## 适用场景

- 为 hiring 等高风险 AI 系统留存可向监管方出示的决策证据
- 上线前扫描代码库定位 EU AI Act 合规缺口
- 通过网关为所有 LLM 调用生成统一审计记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L16: AIR Blackbox is open-source infrastructure for AI agents whose decisions
> L26:  records. The gateway records
> L29: - **Scans.** `air-blackbox comply` reads a codebase and reports gaps against

## 星数曲线

```mermaid
xychart-beta
    title "airblackbox/airblackbox 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-22 25 → 2026-12-21 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8910b9b4fe20` · [字段定义](../../DATASET.md)*

# airblackbox/airblackbox

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/airblackbox/airblackbox) · [官网](https://airblackbox.ai) · 个人维护

**给 AI Agent 做 EU AI Act 合规扫描与防篡改行为记录的工具**

面向部署 AI Agent 的开发者：提供三类能力——以哈希链记录每个 agent 动作并导出可由第三方独立验证的签名文件；扫描代码找出与 EU AI Act（约 40 项检查，覆盖第 9-12、14、15 条）、GDPR 及美国州级 AI 法律的差距并给出修复提示；以及 action 运行前的策略 Gate（允许/禁止/转人工审批）。另有 CycloneDX/SPDX 形式的 AI 组件清单输出。本地运行，无账号无服务器；扫描结果本身声明非认证合规测试。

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

- 防篡改哈希链记录，导出 .air-evidence 签名文件可离线验证
- EU AI Act/GDPR/美国州级 AI 法律差距扫描（50+ 检查）并给出修复提示
- action 运行前的策略 Gate，支持转人工审批与签名回执
- LangChain/CrewAI/AutoGen/OpenAI 等 7 个框架的记录 hook，跨语言经 gateway 记录

## 适用场景

- 为已上线的 AI Agent 建立可第三方核验的行为存档
- 在 CI 中以退出码阻塞未通过合规扫描的提交
- 生成项目所用模型/工具/AI 包的 CycloneDX/SPDX 清单
- 对 agent 的敏感动作设置策略门禁与人工审批

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L40: |**Record**|Every agent action in a tamper-evident chain, exported as a signed file|`air.record(...)`, a framework 
> L41: |**Scan**|Gaps against the EU AI Act, GDPR and US state AI laws, with fix hints|`air-blackbox comply --scan . -v`|
> L83: There are hooks for LangChain, CrewAI, OpenAI, Claude Agent SDK, AutoGen, Google ADK and Haystack. Agents that shar

## 星数曲线

```mermaid
xychart-beta
    title "airblackbox/airblackbox 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-04 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9248120f9b4a` · [字段定义](../../DATASET.md)*

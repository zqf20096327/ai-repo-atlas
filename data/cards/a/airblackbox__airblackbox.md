# airblackbox/airblackbox

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/airblackbox/airblackbox) · [官网](https://airblackbox.ai) · 个人维护

**AI Agent 操作留痕与 EU AI Act 合规扫描工具**

以飞行记录仪为模型的 AI 治理工具：把 agent 每一步操作记入防篡改哈希链并导出可签名验证的 .air-evidence 文件；扫描代码给出 EU AI Act、GDPR 与美国州级 AI 法案的差距检查（50+ 条，约 40 条对应附件条款），支持策略门控在动作执行前拦截；提供 LangChain、CrewAI、AutoGen、OpenAI 等七个框架的 hook 与多语言网关。全部本地运行，无需账号，但导出会向时间戳服务发送哈希，且自带匿名遥测可关闭。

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

- 防篡改操作记录链与可独立验证的签名导出文件
- EU AI Act / GDPR / 美国州 AI 法案差距扫描，50+ 检查项
- 策略门控（允许/禁止/人工审批）在动作执行前生效
- 七框架 hook + 网关，Python/TS 记录字节级一致

## 适用场景

- 为 AI agent 的关键决策留存可验证的操作证据
- 在 CI 中扫描项目并输出 EU AI Act 合规差距清单
- 按策略拦截需要人工审批的高风险 agent 动作

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: Every plane carries a black box. AIR Blackbox is the flight recorder for AI: it keeps a sealed record of what your a
> L11: It also scans your code for EU AI Act gaps, and can stop an action before it runs. Everything runs on your machine.
> L83: There are hooks for LangChain, CrewAI, OpenAI, Claude Agent SDK, AutoGen, Google ADK and Haystack. Agents that shar

## 星数曲线

```mermaid
xychart-beta
    title "airblackbox/airblackbox 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-28 25 → 2026-12-27 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `43dc058cd740` · [字段定义](../../DATASET.md)*

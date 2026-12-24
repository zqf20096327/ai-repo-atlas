# toby-bridges/api-relay-audit

⭐ 944 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/toby-bridges/api-relay-audit) · [官网](https://apirelayaudit.com) · 个人维护 · 中文 README

**本地审计 AI API 中转与 LLM 代理的安全检测工具**

以本地脚本形式对第三方 API 中转、镜像站、网关与 LLM 代理执行 14 步安全检查，覆盖隐藏提示注入、上下文截断、工具调用改写、模型替换信号、SSE 流异常、错误响应泄漏及 Web3 钱包风险，生成分级（LOW/MEDIUM/HIGH）Markdown 报告并保留不确定项。分发方式包括零依赖的 audit.py 脚本、DeepSeek Harness dsh 插件包及 OpenClaw/Hermes agent 技能文件。运行需 Python 标准库与 curl，API key 仅发送到用户指定的中转地址。README 声明其报告不构成安全认证，不能替代人工安全审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 步审计覆盖提示注入、模型替换、工具调用改写、SSE 异常与错误泄漏
- 零 Python 依赖的单文件脚本 audit.py，本地运行，key 仅发往指定中转
- general/web3/full 三种运行档位，web3 档含钱包安全探针（转账指引/签名/私钥拒绝）
- 支持 --format json 输出与 MCP server（summarize_relay_audit）读取既有报告

## 适用场景

- 使用第三方 API 中转或镜像站前检查其是否注入提示或替换模型
- 在生产流量、编码 agent 或钱包相关操作前测试中转行为
- 需要本地可复现的审计报告而非要求提交 key 的网页工具

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L43: API Relay Audit is an independent, local security audit tool for AI API relays
> L118: API Relay Audit checks whether a relay modifies the request or response path between you and the model:
> L129: - `audit.py`: zero-dependency standalone script for quick local audits

## 星数曲线

```mermaid
xychart-beta
    title "toby-bridges/api-relay-audit 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 928 --> 945
    line [929, 933, 934, 938, 939, 940, 941, 942, 941, 942, 943, 944, 943, 943]
```

2026-11-25 929 → 2026-12-24 943（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `374cf0771f14` · [字段定义](../../DATASET.md)*

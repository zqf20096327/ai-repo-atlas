# WebDecoy/botrange

⭐ 11 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/WebDecoy/botrange) · [官网](https://webdecoy.com) · 组织维护

**测试网站机器人防护对五种自动化访客放行/拦截的 CLI**

BotRange 是一个 Go 编写的 CLI 工具，向目标站点发送五类自动化访客（curl、伪造 Chrome、伪造 Googlebot、声称 AI 身份的请求、真实 Chrome），逐页报告 Cloudflare、DataDome、Kasada 等检测器的放行/质询/拦截结果。另提供深度测试 harness：以容器隔离 worker 运行 OWASP 标签场景，可选 LLM agent（OpenAI 或 LM Studio 本地模型）通过四个 MCP 动作自主决定步骤，输出 HTML/JSON/SARIF 报告并支持基线对比与 CI 门禁。安装途径包括 Homebrew、npm 启动器与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一次命令测试五类自动化访客在目标站点的通过情况
- LLM agent 访客经四个 MCP 动作自主浏览，含回放模式与签名 manifest 记录
- 支持离线对比、回放、SARIF/ZAP/Parquet 等可移植输出
- 提供 GitHub Actions 集成与只读本地工作台查看报告

## 适用场景

- 上线前验证站点对爬虫与 AI 访客的拦截策略
- 在 CI 中对自动化策略做回归门禁
- 离线对比策略变更前后检测器响应的差异

## 场景标签

`网络安全` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L90: The AI visitor in `check` sends a request that claims an AI identity. In the full harness, a model can choose each 
> L92: - **Providers:** OpenAI, or a local model served by LM Studio on loopback.
> L188: For deeper testing, the open-source harness compares detector decisions with the actions your application allowed.

## 星数曲线

```mermaid
xychart-beta
    title "WebDecoy/botrange 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 12
    line [3, 6, 8, 11, 11]
```

2026-12-18 3 → 2027-01-01 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `25f8a0bd5541` · [字段定义](../../DATASET.md)*

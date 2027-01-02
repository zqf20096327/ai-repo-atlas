# gaurjin/omna-plugin

⭐ 14 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gaurjin/omna-plugin) · [官网](https://omna.dev) · 个人维护

**本地隐私代理：提示词发给 AI 前遮蔽密钥与个人数据**

运行在本机的代理服务（127.0.0.1:7788）：将 Claude Code、aider、Codex CLI 或任意 Anthropic/OpenAI SDK 应用的请求指向它后，出站请求中的密钥与个人数据被替换为编号占位符，模型返回后在文本中还原、但在 agent 工具调用中保持遮蔽以防密钥泄露。覆盖约 700 种密钥规则与多种国际证件格式（带校验位），提供哈希链式本地凭证日志与 PDF/CSV/JSON 证明报告。macOS 自动配置系统代理（PAC+本地证书），Windows 需 WSL。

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

- 出站遮蔽、回程还原的本地代理，模型看不到真实值
- 约 700 种密钥规则 + 50 种国际证件格式校验位验证
- agent 工具调用中的密钥不还原，防提示注入外泄
- 哈希链凭证日志与审计用证明报告（PDF/CSV/JSON）

## 适用场景

- 使用 AI 编码工具时避免密钥和 .env 内容上传给模型
- 向审计方或客户提供数据未泄露的证明报告
- 团队合规要求下在浏览器/桌面 AI 应用中脱敏

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L18: A small local proxy for AI agents and AI coding tools. Point Claude Code, aider, Codex CLI or any
> L33: - **Secrets** (700 rules: AWS, GitHub, Stripe, OpenAI, Anthropic, database URLs, JWTs, private keys, …) never
> L48: - **Nothing you type is sent to Omna.** Your requests go only to the provider you were already using.

## 星数曲线

```mermaid
xychart-beta
    title "gaurjin/omna-plugin 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 15
    line [10, 13, 14, 14]
```

2026-12-28 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `96a590e6ab82` · [字段定义](../../DATASET.md)*

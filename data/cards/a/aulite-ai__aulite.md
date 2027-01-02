# aulite-ai/aulite

⭐ 255 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/aulite-ai/aulite) · 组织维护

**自托管 LLM 代理：记录防篡改审计日志并标记 EU AI Act/GDPR 风险**

部署在应用与语言模型之间的自托管代理：以 OpenAI 格式转发请求，对每次请求与回答按 146 条规则检查 EU AI Act/GDPR 关注的措辞（8 个 Annex III 领域、个人数据格式），支持咨询与强制两种模式（4 分标记、7 分拒绝，可调）。每条请求写入哈希链防篡改的 SQLite 日志，可发布至 Sigstore Rekor，并生成四种对应 AI Act 义务的 PDF 报告。规则包带签名与版本记录。限制：纯规则对自由措辞与非英语覆盖有限，可选启用发送文本至 Anthropic 的 LLM judge。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 哈希链防篡改审计日志，可发布至 Sigstore Rekor 公共透明日志
- 146 条规则覆盖全部 8 个 Annex III 领域，规则包带签名与版本记录
- Advisory/Enforcing 两种模式，评分阈值可调，支持流式响应
- 生成对应 AI Act Art. 12/27/72/73 义务的四种 PDF 与 JSON 报告

## 适用场景

- 为 EU AI Act 高风险系统的日志留存与监控义务提供证据
- 拦截招聘、信贷等场景中的违规请求措辞
- 审计应用对 AI 的全部调用记录并按需擦除个人数据

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: Aulite is a self-hosted proxy between your application and its language models. It checks every request and answer 
> L84: Aulite works with OpenAI, Anthropic, Azure OpenAI and everything that speaks the OpenAI format, such as Ollama, vLL

## 星数曲线

```mermaid
xychart-beta
    title "aulite-ai/aulite 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 249 --> 255
    line [250, 254, 254]
```

2026-12-30 250 → 2027-01-02 254（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d898699afe19` · [字段定义](../../DATASET.md)*

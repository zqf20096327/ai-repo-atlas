# newmean-ai/pii

⭐ 221 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/newmean-ai/pii) · [官网](https://pii.newmean.ai) · 组织维护 · 中文 README

**开发者在文本送入 LLM 前检测并掩码 PII 的端侧库**

一个多语言 PII 检测与掩码 SDK：在文本发送给 OpenAI、Anthropic 或任意 LLM 之前识别并替换个人信息为编号占位符，检测在浏览器、移动设备或服务器本地运行，原文不离开设备。提供 54 种语言、四档模型体积（2.6–15.5 MB），支持 vault 机制将占位符在模型回复与允许的工具调用中还原为真实值。以 JavaScript/TypeScript、Python、Swift、Kotlin、Flutter、Rust 包发布，Apache-2.0 许可含商用。README 注明无法检出全部 PII，不构成匿名保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 54 种语言、11+2 个标签的端侧 PII 检测，模型 2.6–15.5 MB
- vault 机制使掩码可逆，占位符可在回复与工具调用中还原
- 表格模式（CSV/TSV）掩码后仍为合法表格，支持表头上下文
- 提供 Vercel AI SDK、LangChain/LangChain.js、LiteLLM、Presidio、Langfuse 集成

## 适用场景

- 在调用 LLM API 前掩码用户消息中的姓名、邮箱、电话等个人信息
- 浏览器或移动应用中本地处理文本，原文不出设备
- 对调查问卷、表单导出的 CSV 做批量 PII 掩码

## 场景标签

 · 领域:数据隐私/LLM 安全

## 证据(README 行号)

> L5: **Mask PII before it reaches OpenAI, Anthropic or any LLM.** Detect and mask personal information (names, emails, ph
> L15: - Used in your own code, before calls to the OpenAI and Anthropic APIs (GPT and Claude models) or any other LLM: it
> L126: Detection runs in your own process: in a web page or Node.js through WebAssembly, and in Python, iOS, Android, Flu

## 星数曲线

```mermaid
xychart-beta
    title "newmean-ai/pii 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 205 --> 222
    line [206, 207, 208, 209, 211, 213, 214, 215, 216, 218, 221, 221]
```

2026-12-03 206 → 2027-01-01 221（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a4ca8de85033` · [字段定义](../../DATASET.md)*

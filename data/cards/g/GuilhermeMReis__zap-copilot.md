# GuilhermeMReis/zap-copilot

⭐ 3 · JavaScript · MIT · 推送 2026-11-08 · [GitHub](https://github.com/GuilhermeMReis/zap-copilot) · 个人维护

**面向销售人员在 WhatsApp Web 内分析对话并按脚本回复的 Chrome 扩展**

开源 Chrome 扩展，将 AI 销售助手嵌入 WhatsApp Web：分析当前对话（漏斗阶段、意向、异议、脚本进度）、按用户自定义销售脚本与语气建议下一条消息、用 AI 提议并定时发送跟进、支持不活跃节奏序列与按对话开启的自动回复试点（均有倒计时确认）。纯 JavaScript、无构建步骤，本地运行、无自有服务器，API 密钥与脚本存于 chrome.storage.local；对话文本仅在请求时发送到所选 AI 提供商。仅读取屏幕已加载的最近约 40 条消息，依赖 WhatsApp Web 页面结构，布局变更可能需要更新选择器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话分析：摘要、漏斗阶段、意向与异议识别、脚本进度定位
- 按用户脚本生成建议回复，用户审阅后发送；可选自动回复试点
- AI 提议跟进时间与内容，支持可配置的不活跃节奏序列
- 本地运行：密钥与脚本存于浏览器，无项目自有服务器

## 适用场景

- 在 WhatsApp Web 上按销售脚本跟进潜在客户
- 让 AI 总结对话并起草下一句回复供人工确认
- 为未回应的潜在客户配置自动跟进节奏

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Extensão open source para o Chrome que coloca uma IA de vendas dentro do WhatsApp Web.** · Site: zap.mavra.app · B
> L8: - **Analisar a conversa aberta**: resumo, etapa do funil, temperatura do lead, intenção, objeções e em que passo do 
> L16: Tudo roda na sua máquina. Não existe servidor do Zap Copilot: a chave, o script e os follow-ups ficam no `chrome.st

## 星数曲线

```mermaid
xychart-beta
    title "GuilhermeMReis/zap-copilot 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c5e6b962f762` · [字段定义](../../DATASET.md)*

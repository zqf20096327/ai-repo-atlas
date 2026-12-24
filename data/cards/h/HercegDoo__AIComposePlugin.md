# HercegDoo/AIComposePlugin

⭐ 11 · PHP · MIT · 推送 2026-11-25 · [GitHub](https://github.com/HercegDoo/AIComposePlugin) · 个人维护

**为 Roundcube 邮件系统提供 AI 撰写、摘要与翻译的插件**

面向 Roundcube webmail 的插件，在撰写界面加入按指令生成邮件、改写选中文本、主题建议、回复草稿，并为收件提供摘要与全文翻译。支持 OpenAI 与 Gemini 完成全部功能，Ollama 用于本地摘要与翻译。用户可保存风格、长度、创意度与语言偏好，可从发件箱取最多三封历史邮件作为个人文风参考（管理员可关闭）。通过 Composer 或手动方式安装，需配置所选服务商的 API key；调试日志默认关闭，开启后记录含私密邮件内容的请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按指令生成邮件、回复草稿与选中文本改写，兼容纯文本/HTML 编辑器
- 收件摘要与全文翻译，摘要按用户缓存七天
- 从 Sent 文件夹提取最多三封邮件作为个人文风参考
- 支持 OpenAI、Gemini 与本地 Ollama，可注册新 provider

## 适用场景

- 自托管 Roundcube 邮件服务器为用户提供 AI 写信辅助
- 快速起草对外邮件并按个人文风生成回复
- 对长邮件生成摘要并进行多语言翻译

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: AIComposePlugin adds AI-assisted email writing, subject suggestions, incoming-message summaries, translation, and re
> L23: - **Provider choices:** OpenAI and Gemini support email composition, subjects, summaries, and full-message translat
> L24: - **Roundcube integration:** The interface uses the Elastic skin, localized labels, and light and dark theme stylin

## 星数曲线

```mermaid
xychart-beta
    title "HercegDoo/AIComposePlugin 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-17", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-12 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d9e4ea3d6173` · [字段定义](../../DATASET.md)*

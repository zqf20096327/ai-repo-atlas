# lufox-digital/t3x-cowriter

⭐ 10 · PHP · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/lufox-digital/t3x-cowriter) · [官网](https://docs.typo3.org/p/netresearch/t3-cowriter/main/en-us/)

**为 TYPO3 编辑者提供 CKEditor 内 AI 写作辅助的扩展**

面向 TYPO3 v13/v14 后台编辑者的 AI 内容助手：在 CKEditor 中提供任务式对话框（改进、总结、扩写、语法修正、翻译）、图像生成替代文本、10+ 语言翻译、字段建议、可选的行内续写与受众改写变体等功能。所有请求经 TYPO3 后端代理，API key 加密存储不暴露前端，带每用户速率限制与内容消毒。基于 netresearch/nr-llm 抽象层接入多家 LLM 提供商，经 Composer 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务式对话框含预览确认后插入，支持 10+ 语言翻译
- 图像分析与替代文本生成，图像生成默认关闭可配置
- 工具调用让 LLM 查询 TYPO3 内容，支持流式 SSE 输出
- API key sodium 加密存储、后端代理、20 次/分钟速率限制

## 适用场景

- 让 TYPO3 网站编辑者在后台直接用 AI 改写和润色页面内容
- 为图片批量生成替代文本提升可访问性
- 为页面标题、SEO 字段等生成候选值并逐项审核应用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L25: AI-powered content assistant for TYPO3 CKEditor - write better content with help from AI.
> L43: - **Multi-Provider Support**: Works with all LLM providers supported by nr-llm (OpenAI, Claude, Gemini, etc.)
> L54: - TYPO3 v13.4 LTS or v14.3 LTS

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/t3x-cowriter 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-28"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-28 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ddadbebef3b2` · [字段定义](../../DATASET.md)*

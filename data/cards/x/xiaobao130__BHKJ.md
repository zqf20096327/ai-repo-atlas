# xiaobao130/BHKJ

⭐ 6 · JavaScript · 推送 2026-12-15 · [GitHub](https://github.com/xiaobao130/BHKJ) · [官网](https://bhwlkj.bond) · 个人维护 · 中文 README

**DSH 插件：聚合免费 AI 模型额度池的 OpenAI 兼容网关**

面向 DSH 的免费 AI 模型插件，以网关形式聚合多家模型源的免费额度池，经服务器统一调度、自动摘除失效上游并定时轮换补池。未授权每 IP 每天 20 次体验；对仓库点 Star 并完成 GitHub 授权后解锁不限量额度，网关每 24 小时复查 Star 状态，取消即回落。插件不收集对话内容，上游密钥仅存服务器。提供 dsh 命令、GitHub 源码与插件市场三种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容网关，经 /v1/models 提供动态模型车道列表
- Star + GitHub 授权作为解锁凭证，每 24h 自动复查
- 服务端调度免费额度池，死上游自动摘除、备池自动顶替
- 插件包内不含密钥，上游密钥仅存服务器

## 适用场景

- 在 DSH 中免费体验多家模型并流式对话
- 不想购买或配置自己的 API Key 时接入模型调用
- 通过插件市场快速装上即用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: BHWLKJ 车道聚合多家模型源的免费额度池，服务端网关统一调度、自动摘除失效上游、定时轮换补池。你只需要 **Star** 本仓库作为使用凭证——Star 数帮我们扩散，免费额度帮你白嫖。
> L6: **Gemini-4 (hydrogen/carbon/neon) · GPT-6 全系 · Claude Opus-4.6/4.8 · DeepSeek-V4-Pro · Kimi-K3/K2.7 · GLM-5.x · Qwen


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `17df21b9d5ea` · [字段定义](../../DATASET.md)*

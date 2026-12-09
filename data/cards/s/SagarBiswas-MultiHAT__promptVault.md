# SagarBiswas-MultiHAT/promptVault

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/SagarBiswas-MultiHAT/promptVault) · [官网](https://promptvault.multihat.dev/) · 个人维护

**面向 AI 重度用户的离线加密提示词管理与优化库**

本地优先的 AI 提示词库：以 AES-256-GCM 加密存储于浏览器，支持分类、收藏、全文搜索、{{variable}} 模板填空、JSON 备份导入导出与使用统计。内置 AI Librarian 通过后端代理调用 Gemini（多 key 池）与 Groq 回退，对提示词打分、改写并建议标题/分类/标签。可选 Supabase 云同步（Google 登录、LWW 合并）。以 Edge/Chromium 扩展与 Web 应用形式分发，扩展支持 Alt+P 快捷选取与 /pv 命令注入提示词。公开仓库为社区版，云平台、扩展构建与 Pro 功能由 PromptVault MAX Engine 提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AES-256-GCM 本地加密与 PBKDF2（600,000 次迭代）密钥派生
- AI Librarian 对提示词评分、改写并建议分类标签（Gemini + Groq 回退）
- 动态 {{variable}} 模板填空后复制到剪贴板
- Edge 扩展提供 Alt+P 快捷选取、/pv 命令触发与网页剪藏

## 适用场景

- 把散落在聊天记录里的提示词集中加密管理
- 让内置 AI 助手评估并改写提示词质量
- 在 ChatGPT/Claude/Gemini 等聊天框内一键注入提示词
- 多设备间同步提示词库（可选）

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L126: **PromptVault is a personal library for those prompts.** Think of it like a recipe book, but instead of cooking in
> L145: Not sure if your prompt is well-written? The **AI Librarian** can:
> L167: ### ☁️ Optional Cloud Sync

## 星数曲线

```mermaid
xychart-beta
    title "SagarBiswas-MultiHAT/promptVault 星数(近 2 点)"
    x-axis ["2026-11-10", "2026-12-09"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-10 35 → 2026-12-09 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7dffca5377d7` · [字段定义](../../DATASET.md)*

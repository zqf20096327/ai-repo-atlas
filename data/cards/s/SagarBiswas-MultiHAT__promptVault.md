# SagarBiswas-MultiHAT/promptVault

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/SagarBiswas-MultiHAT/promptVault) · [官网](https://promptvault.multihat.dev/) · 个人维护

**离线加密的 AI 提示词管理库，供 AI 用户保存与优化 prompt**

浏览器端运行的隐私优先提示词管理工具：以 AES-256-GCM 本地加密存储提示词，支持分类、收藏、全文搜索、使用统计与 {{变量}} 模板填充；内置 AI Librarian 可为提示词打分、改写并生成标题/分类/标签，后端经 Gemini 多密钥池与 Groq 回退提供服务；可选 Supabase 云同步与 JSON 导入导出。以 Microsoft Edge/Chromium 扩展分发，支持 Alt+P 快捷注入与 /pv 命令触发。注意：云平台、扩展构建与部分 Pro 功能由 MAX Engine 提供，不在本仓库内。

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

- AES-256-GCM 本地加密 + PBKDF2-SHA-256（600,000 次迭代）与恢复密钥机制
- AI Librarian 对提示词评分、改写、建议标题与标签
- {{variable}} 模板填充与一键复制到任意 AI 工具
- Edge 扩展内 Alt+P 选择器与 /pv 命令，支持 ChatGPT/Claude/Gemini 等页面

## 适用场景

- 把散落在聊天记录和笔记里的常用提示词集中加密管理
- 复用模板提示词时快速填空生成变体
- 让内置 AI 助手评估并改写写得不好的提示词
- 多设备间可选云同步提示词库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L65: PromptVault is a privacy-first, client-encrypted AI prompt workbench and local library built with an offline-first 
> L124: If you use AI tools like ChatGPT, Gemini, or Claude, you've probably written some really good instructions (called
> L133: Everything is stored directly in your browser. No sign-up required. No ads. No data sharing. You own your vault.

## 星数曲线

```mermaid
xychart-beta
    title "SagarBiswas-MultiHAT/promptVault 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-04 35 → 2027-01-02 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8e17ebdcd98e` · [字段定义](../../DATASET.md)*

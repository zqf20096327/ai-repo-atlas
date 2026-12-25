# Dicklesworthstone/chat_shared_conversation_to_file

⭐ 30 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Dicklesworthstone/chat_shared_conversation_to_file) · 个人维护

**把 ChatGPT/Gemini/Grok/Claude 分享链接导出为 Markdown+HTML 的 CLI**

单文件 Bun CLI：接收四家 AI 助手的公开分享链接，用无头浏览器抓取页面，按各平台选择器与回退链提取对话内容，经 Turndown 转换生成保留代码围栏与语言标注的 Markdown，并附带零 JS 的静态 HTML 副本（含 TOC、highlight.js）。文件名由标题 slug 化并自动避让冲突。可选通过 GitHub CLI 一键发布到 GitHub Pages 微站；Claude.ai 因 Cloudflare 防护需复制本机 Chrome 会话 cookies 经 DevTools 协议提取，故要求已安装并登录 Chrome。首次运行需下载 Playwright Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四平台公开分享链接统一导出为 Markdown 与静态 HTML 双格式
- 保留代码围栏语言标注、去除引用标签、确定性文件名防覆盖
- 可选一键发布到 GitHub Pages（默认仓库 my_shared_conversations）
- Claude.ai 经复制 Chrome 会话 cookies 的 CDP 方式绕过自动化拦截

## 适用场景

- 把与 AI 助手的长对话存档为本地 Markdown 文件
- 为分享的对话生成静态网页便于托管与检索
- 在 CI 中静默抓取分享链接为纯 Markdown

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L8: Single-file Bun-native CLI that turns public ChatGPT, Gemini, Grok, and Claude share links into clean Markdown + HTM
> L20: - **Multi-provider**: Works with public shares from ChatGPT (`chatgpt.com/share`), Gemini (`gemini.google.com/share

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/chat_shared_conversation_to_file 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-19", "2026-12-25"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-26 29 → 2026-12-25 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b08db18e666e` · [字段定义](../../DATASET.md)*

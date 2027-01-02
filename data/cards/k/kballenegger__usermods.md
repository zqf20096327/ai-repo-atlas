# kballenegger/usermods

⭐ 10 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kballenegger/usermods) · 个人维护

**通过对话让 LLM 生成 userscript 以定制任意网站的浏览器扩展**

开源浏览器扩展：在任意页面的侧边栏与所选 LLM 对话，扩展会读取页面 DOM、元素与计算样式并截图，由模型编写 userscript 并实际运行测试后，以 Try/Save 方式交付给用户；保存的脚本在匹配页面自动加载。支持导出为标准 .user.js、分享到 GitHub gist 或 Greasy Fork，并可从 Tampermonkey 备份文件整体迁移。无服务器、无账号、无遥测，密钥与数据存于扩展本地；提供 Chrome 与 Safari 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对话生成 userscript：模型读取真实 DOM、运行脚本自测后才提案
- 支持 Anthropic/OpenAI/xAI/OpenRouter 及任意 OpenAI 兼容端点（含 Ollama、LM Studio、vLLM 等本地后端）
- Tampermonkey 一次性导入与 GM_* API、@require/@resource/@connect 兼容
- mods 导出为带 ==UserScript== 头的标准脚本，MIT 许可

## 适用场景

- 在任意网页上通过描述需求生成页面修改脚本
- 把现有 Tampermonkey 脚本库迁移过来并用对话继续编辑
- 用订阅账号（ChatGPT/SuperGrok 登录）代替 API key 驱动定制
- 一次性任务：让模型在页面上运行脚本提取下载链接等

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Vibe-code userscripts in place.** An open-source browser extension that lets you customize any website by chatting
> L9: Open the side panel on any page, describe what you want changed, and usermods inspects the page, writes a userscript
> L21: - **The model actually sees the page.** It reads a pruned DOM, lists elements, reads computed styles, takes screens

## 星数曲线

```mermaid
xychart-beta
    title "kballenegger/usermods 星数(近 4 点)"
    x-axis ["2026-10-22", "2026-11-02", "2026-11-06", "2026-11-07"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-10-22 3 → 2026-11-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1a36263f5ef0` · [字段定义](../../DATASET.md)*

# tokeny-ai/TokenyTab

⭐ 13 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tokeny-ai/TokenyTab) · [官网](https://tokeny-ai.github.io/TokenyTab/) · 组织维护 · 中文 README

**AI 原生新标签页工作台：把网站变成 AI 可用工具**

Chrome/Edge MV3 扩展形式的新标签页与侧边栏工作台，基于 pi Agent 引擎运行 AI 智能体。核心机制是内置 107 个网站工具，复用浏览器登录态调用 Photopea、QuickChart、代码沙箱等网页应用，并提供 12 个浏览器操作工具在独立标签页执行网页操作。数据全部存于本地（IndexedDB/chrome.storage.local），模型调用走用户自带 API Key（BYOK）。支持 Chrome 120+，可下载发行版加载或从源码构建（Node.js 22+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 107 个网站工具，复用浏览器登录态，5 种执行模式
- 12 个浏览器操作工具基于可访问性快照与 [ref=eN] 引用，在独立标签页运行
- BYOK 接入 DeepSeek、Kimi、智谱、Claude、OpenAI 及自定义 OpenAI 兼容端点
- 零服务器本地存储，可选权限按需开启，支持 zip 备份导出

## 适用场景

- 把新标签页变成 AI 驱动的个人工作台
- 让 AI 用我的网站登录态去画图、修图、跑代码验证
- 在任意网页侧边栏里总结、收藏、截图提问
- 用自然语言找回模糊记忆中的浏览历史页面

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L23: > TokenyTab 把浏览器上下文（标签页、历史、书签）、个人知识库、任务专注和 107 个开箱即用的网站工具整合成一个由 AI 驱动的新标签页与侧边栏工作台。**没有后端服务器，不上传个人数据，无需折腾 API Key 或 
> L29: - **不只是搜索，而是把专业网站变成 AI 生产力能力**：直接让 AI 驱动 **Photopea** 脚本修图、**iLoveIMG** 去背景 / 人脸打码 / 图像放大、**QuickChart** 画 2x 高清统计图
> L44: - **主流模型任选**：开箱支持 DeepSeek、Kimi、智谱、Claude、OpenAI 以及任意自定义 OpenAI 兼容端点（含本地模型 / 中转服务）。

## 星数曲线

```mermaid
xychart-beta
    title "tokeny-ai/TokenyTab 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 3 --> 14
    line [4, 6, 7, 8, 10, 11, 12, 13, 13]
```

2026-11-30 4 → 2026-12-24 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6d2f28ed8bb7` · [字段定义](../../DATASET.md)*

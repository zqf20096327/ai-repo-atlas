# upzare/Waffy

⭐ 71 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/upzare/Waffy) · [官网](https://waffy.io) · 个人维护

**开源 Chrome AI 浏览器助手：总结、写作与自动化**

Waffy 是面向 Chrome 及兼容 Chromium 浏览器的开源 AI 助手扩展，提供网页总结、跨标签页研究、页面内起草改写文本、浏览器自动化以及本地 ARM64 Debian 虚拟机（Waffy's Computer）执行任务。支持登录账号或手动配置模型来源（内置浏览器 AI、Ollama/LM Studio 本地服务、自带 API key 的云服务商），可接入 MCP 服务器工具、导入 SKILL.md 格式的可复用 Agent Skills，并带跨会话记忆功能。可从 Chrome 商店安装或用 Bun 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六阶段模型配置：Chat/Computer/Planning/Execution/Output/Step 各自选模型
- 内置 MCP 客户端，可发现并调用 Model Context Protocol 服务器工具
- 内置本地 ARM64 Debian 虚拟机，支持 /computer 执行任务与文件夹共享
- 支持 Ollama、LM Studio 等 OpenAI 兼容本地端点及多种云服务商

## 适用场景

- 在网页上直接总结内容、草拟回复、修正语法或调整语气
- 让助手自动填写表单、点击流程、跨标签页完成重复操作
- 在本地虚拟机中克隆仓库、安装依赖、跑测试并预览 Web 应用
- 导入 SKILL.md 技能以复用比价、审页、研究笔记等流程

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Waffy** is a free, open-source AI browser assistant for Chrome and compatible Chromium browsers. Use it to summari
> L10: Choose **Sign in to Waffy** to continue with Google or Microsoft, or **Configure Manually** to use built-in browser

## 星数曲线

```mermaid
xychart-beta
    title "upzare/Waffy 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 43 --> 74
    line [45, 46, 52, 58, 59, 64, 66, 68, 71, 72, 71, 71]
```

2026-11-27 45 → 2026-12-26 71（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8d44736f0fda` · [字段定义](../../DATASET.md)*

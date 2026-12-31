# upzare/Waffy

⭐ 70 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/upzare/Waffy) · [官网](https://waffy.io) · 个人维护

**Chrome 浏览器 AI 助手扩展：网页摘要、写作与自动化**

面向 Chrome 及兼容 Chromium 浏览器的开源 AI 助手扩展，提供网页摘要与聊天、跨标签页检索研究、页面内文本起草改写、浏览器自动化、可复用 Agent Skills、MCP 工具集成与跨会话记忆。安装时附带一个本地 ARM64 Debian 虚拟机（Waffy's Computer），可执行命令行任务。模型接入支持官方账号、浏览器内置 AI、本地服务器与多家云供应商 API key，按阶段（Chat/Computer/Planning/Execution 等）分别配置模型。可从 Chrome 商店安装或用 Bun 从源码构建。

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

- 内置 MCP 客户端，可发现并调用外部 MCP 服务器工具
- 安装即提供本地 ARM64 Debian 虚拟机，支持命令执行、端口预览与文件夹共享
- 按阶段配置模型，支持本地 Ollama/LM Studio 与多家云 API
- 导入 SKILL.md 格式的可复用 Agent Skills

## 适用场景

- 总结网页内容并对多个标签页做对比研究
- 在页面输入框中直接起草或改写回复
- 让 AI 自动填写表单、点击流程操作网页
- 在浏览器内置的本地 Linux 环境中跑代码任务

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Waffy** is a free, open-source AI browser assistant for Chrome and compatible Chromium browsers. Use it to summari
> L58: Browser automation is on by default. You can turn it off during setup or in **Settings → General**. Use `/automate`

## 星数曲线

```mermaid
xychart-beta
    title "upzare/Waffy 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-31"]
    y-axis "stars" 43 --> 74
    line [45, 46, 52, 58, 59, 64, 66, 68, 71, 72, 71, 70]
```

2026-12-01 45 → 2026-12-31 70（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6ee98d6bdfb5` · [字段定义](../../DATASET.md)*

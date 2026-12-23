# upzare/Waffy

⭐ 72 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/upzare/Waffy) · [官网](https://waffy.io) · 个人维护

**Chrome 浏览器 AI 助手扩展：网页总结、写作与自动化**

面向 Chrome 及兼容 Chromium 浏览器的开源 AI 助手扩展：提供网页摘要与多标签页研究、页面内文本起草与改写、浏览器自动化（基于截图定位元素执行点击/输入/切标签）、可复用 Agent Skills（导入 SKILL.md）以及 MCP 服务器工具调用。安装时内置一个本地 ARM64 Debian 虚拟机（/computer 模式），可运行命令、共享文件夹。模型来源支持浏览器内置 AI、本地服务器（Ollama/LM Studio）或自备 API key 的云服务商；聊天、计划、执行等阶段可分别配置模型。隐私部分声明密钥与记忆本地存储，默认开启匿名使用统计。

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

- 支持 Chat/Automate/Computer 三种模式（/chat、/automate、/computer 切换）
- 内置 MCP 客户端，可接入 Streamable HTTP 端点并调用其工具
- 自动化按阶段（Chat/Planning/Execution/Output 等）分别配置模型
- 内置本地 ARM64 Debian 虚拟机与离线记忆嵌入模型 all-MiniLM-L6-v2

## 适用场景

- 总结当前页面或跨多个打开的标签页做资料研究
- 在页面输入框中直接让 AI 起草或改写回复
- 让 AI 自动填写表单、走完多步网页流程
- 在浏览器内的虚拟机里让 AI 克隆仓库、装依赖、跑测试

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Waffy** is a free, open-source AI browser assistant for Chrome and compatible Chromium browsers. Use it to summari
> L91: ## Supported providers
> L60: Waffy plans the task and uses screenshots to locate page elements. It can click, type, drag, scroll, choose dropdow

## 星数曲线

```mermaid
xychart-beta
    title "upzare/Waffy 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-23"]
    y-axis "stars" 42 --> 74
    line [44, 45, 46, 52, 58, 59, 64, 66, 68, 71, 72]
```

2026-11-24 44 → 2026-12-23 72（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `cb91acf8c423` · [字段定义](../../DATASET.md)*

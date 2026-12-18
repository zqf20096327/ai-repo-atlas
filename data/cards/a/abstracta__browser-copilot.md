# abstracta/browser-copilot

⭐ 148 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/abstracta/browser-copilot) · 组织维护

**浏览器扩展+框架：为任意网页应用构建和使用 AI 助手**

一个浏览器扩展与配套框架：用户可从 releases 下载安装扩展，配置 copilot（AI 助手）的 base URL 后在聊天侧边栏使用；copilot 可按网页应用自动激活、提取页面内容做摘要/问答、生成内容、填写表单、调用服务 API。开发者可基于 agent-mock/agent-simple/agent-extended 示例编写自己的 copilot，含 manifest.json 端点规范、Keycloak 认证选项与 file: 链接支持。扩展部分面向消费者使用，agent 部分面向开发者构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- copilot 按 web 应用自动激活（如 Mail 应用加载时启用 Mail Copilot）
- 提取页面内容做摘要/问答、生成邮件正文、填写表单、调用任意服务 API
- chat 中 '/' 快速调用保存的 prompts
- copilot 可返回 file: 链接打开本地/网络共享文档（含安全限制策略）

## 适用场景

- 在邮件等网页应用中直接让 AI 助手总结邮件、回答邮件内容问题
- 让 copilot 自动为 web 表单生成并填入测试数据
- 开发者基于示例 agent 为自己的 web 应用构建专属 AI 助手

## 场景标签

`Agent 框架` `AI 助手` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: Browser Copilot is a browser extension that allows you to use existing or custom-built AI assistants to help you in 
> L9: The goal is to provide a versatile UI and simple framework to implement and use an ever-increasing set of copilots (
> L56: To develop a new agent, you can refer to the agent-mock, agent-simple or agent-extended folders. The later is the m

## 星数曲线

```mermaid
xychart-beta
    title "abstracta/browser-copilot 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 147 --> 149
    line [148, 148]
```

2026-12-17 148 → 2026-12-18 148（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `687359a65311` · [字段定义](../../DATASET.md)*

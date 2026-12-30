# abstracta/browser-copilot

⭐ 149 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/abstracta/browser-copilot) · 组织维护

**浏览器扩展+框架：为任意 Web 应用使用和构建 AI 助手**

一个浏览器扩展与配套框架，用户可在任意 Web 应用中接入已有或自建的 AI 助手（copilot）。扩展按 Web 应用自动激活对应 copilot，支持从当前页面提取信息并生成摘要、回答页面内容相关问题、按用户请求生成文本或填充表单字段，并可通过 service API 获取额外信息。助手以 base URL（manifest.json 所在位置）方式配置，项目自带 agent-mock/agent-simple/agent-extended 示例实现，agent 端可经 docker-compose 或 devbox 运行；扩展安装需从 releases 下载 zip 并在开发者模式下加载。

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

- 按 Web 应用自动激活对应 copilot（如邮件应用激活 Mail Copilot）
- 提取当前页面内容做摘要/问答，生成文本或填充表单
- 以 base URL 配置 copilot，附 agent-mock/simple/extended 三套示例实现
- 聊天中可用 file: URL 链接打开本地或网络共享文档，带安全限制

## 适用场景

- 在邮件 Web 应用中对当前邮件做摘要与问答
- 让 copilot 按请求生成邮件正文或填充表单测试数据
- 开发自己的 Web 应用 AI 助手并挂到该扩展上使用

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Browser Copilot is a browser extension that allows you to use existing or custom-built AI assistants to help you in 
> L9: The goal is to provide a versatile UI and simple framework to implement and use an ever-increasing set of copilots (

## 星数曲线

```mermaid
xychart-beta
    title "abstracta/browser-copilot 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-28", "2026-12-30"]
    y-axis "stars" 147 --> 150
    line [148, 149, 149]
```

2026-12-17 148 → 2026-12-30 149（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e6a1a8cc83df` · [字段定义](../../DATASET.md)*

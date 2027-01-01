# parksben/opensider

⭐ 20 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/parksben/opensider) · 个人维护 · 中文 README

**浏览器侧栏客户端：驱动本地 ACP Agent 操作当前网页**

面向 Chromium 浏览器的扩展程序，通过本地 bridge 以 ACP 协议启动并控制已安装的 Agent CLI（如 Claude Code、Codex、OpenCode、Cursor），在侧栏对话中把导航、点击、填表、截图注入为 Agent 工具，直接作用于用户当前打开的页面并复用其登录与表单状态。所有会话与产物存于本地 ~/.opensider，不上传服务器。前提是本机已运行支持 ACP 的 Agent CLI，桌面版 Agent 应用不被支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 协议驱动本地 Agent CLI，在浏览器侧栏对话
- 把导航、点击、表单填写、截图作为工具注入 Agent，在当前页面实时执行
- 复用浏览器已有的登录会话与表单状态，数据不外传
- 划词翻译/搜索、元素选取提问等页面交互功能

## 适用场景

- 让本地 Agent 在已登录页面上自动填表、采集信息
- 划词后直接让 Agent 翻译或搜索选中文本
- 在浏览器中与本地 CLI Agent 对话而无需切到终端

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10: OpenSider drives the local Agent CLIs you already use — Claude Code, Codex, OpenCode, Cursor and other ACP agents —
> L96: OpenSider is itself an Agent client: its local bridge starts an Agent process and uses ACP to carry sessions, strea

## 星数曲线

```mermaid
xychart-beta
    title "parksben/opensider 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 20, 20]
```

2026-12-02 18 → 2027-01-01 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `973d8258cc2b` · [字段定义](../../DATASET.md)*

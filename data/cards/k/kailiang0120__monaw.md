# kailiang0120/monaw

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/kailiang0120/monaw) · 个人维护 · 中文 README

**面向 Windows 用户的文件/浏览器/桌面自动化 AI Agent 应用**

基于 Electron+React+Python 3.11 的 Windows 桌面 AI Agent：在聊天中处理项目文件与 shell 命令，通过 Chrome 扩展做浏览器自动化，经 UI Automation 树读取 Windows 应用控件；支持后台任务、playbook 保存、定时任务、MCP 工具接入与 Telegram 远程提交。数据（聊天/记忆/工件）本地存储，密钥用 Windows 数据保护加密；模型由用户自选 OpenAI/ChatGPT/Gemini 连接。安装包未签名，需核对 SHA-256；浏览器自动化要求 Chrome 125+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件/浏览器/Windows 桌面三类自动化任务，支持后台 Chrome 只读预览
- 权限分级（Default/Full Access/Auto Review/Custom）与沙箱设置
- 本地存储聊天/记忆/工件，密钥经 Windows 数据保护加密
- 支持 MCP 工具、定时任务与 Telegram 远程提交

## 适用场景

- 在对话中让 Agent 读写项目文件并执行 shell 命令
- 自动化 Chrome 浏览器与 Windows 应用操作流程
- 本地 CSV/XLSX 库存报表按 SKU 比对并保存为可复用工作流
- 通过 MCP 或 Telegram 接入额外工具与远程任务入口

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A Windows assistant for files, browsers, and desktop workflows.
> L63: |**Work with files and code**|Read and edit project files, run shell commands, and give each conversation its own w
> L65: |**Choose your model**|Connect an OpenAI API key, sign in with your ChatGPT account, or use a Google Gemini API key

## 星数曲线

```mermaid
xychart-beta
    title "kailiang0120/monaw 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-12", "2026-12-18"]
    y-axis "stars" 85 --> 92
    line [86, 87, 88, 89, 90, 91, 91]
```

2026-11-19 86 → 2026-12-18 91（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `29871d0ca0ab` · [字段定义](../../DATASET.md)*

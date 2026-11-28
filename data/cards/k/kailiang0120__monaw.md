# kailiang0120/monaw

⭐ 89 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/kailiang0120/monaw) · 个人维护

**Windows 桌面 AI 代理：文件、浏览器与桌面自动化**

基于 Electron + Python 后端的 Windows 桌面 AI 助手应用：读写项目文件、运行 shell 命令、经 Chrome 扩展自动化浏览器、用 pywinauto 操作 Windows 应用。模型连接支持 ChatGPT 账号登录、OpenAI API key、Google Gemini API key 三种方式；支持 MCP 工具接入、任务调度、Telegram 远程下发、四级权限与沙箱设置。数据本地存储，密钥经 Windows 数据保护加密。仅提供 Windows x64 安装包，安装包未签名，macOS/Linux 构建不可用。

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

- 文件/浏览器/Windows 桌面三类自动化：shell 命令、Chrome 扩展、pywinauto
- 三种模型接入：ChatGPT 账号登录、OpenAI API、Gemini API，可在聊天框切换
- MCP 工具（stdio 与 Streamable HTTP）、任务调度、Telegram 远程任务
- Default/Full Access/Auto Review/Custom 四级权限与独立沙箱设置，本地存储与密钥加密

## 适用场景

- 自动化日常桌面任务并跨工具连接在一个聊天入口
- 让代理读写项目文件并审查 Git 跟踪的改动
- 通过 Chrome 扩展自动化浏览器操作
- 通过 Telegram 远程下发任务并接收结果

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Your AI assistant for files, browsers, and Windows apps.
> L31: |**Choose your model**|Connect an OpenAI API key, sign in with your ChatGPT account, or use a Google Gemini API key
> L173: |Agent orchestration|A **custom Python runtime and turn loop** assemble prompts, call models, authorize actions, e

## 星数曲线

```mermaid
xychart-beta
    title "kailiang0120/monaw 星数(近 9 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28"]
    y-axis "stars" 81 --> 90
    line [82, 83, 82, 84, 86, 87, 88, 89, 89]
```

2026-10-26 82 → 2026-11-28 89（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `fc72dd23fed3` · [字段定义](../../DATASET.md)*

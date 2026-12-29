# VoxDroid/Galamay

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/VoxDroid/Galamay) · [官网](https://voxdroid.github.io/Galamay/) · 个人维护

**把浏览器中的 ChatGPT/Gemini 等网页聊天接入本地文件、命令与工具的桌面代理**

由浏览器扩展与桌面应用两部分组成：扩展监听网页聊天（ChatGPT、Gemini、claude.ai、Grok、DeepSeek 等）回复中的工具调用块，桌面应用按用户授权的文件夹与规则执行文件操作、命令、Git 以及通过 MCP 连接的 Blender、Roblox Studio、Figma 等程序。无需 API key，沿用用户已有聊天账号。每次改动需用户批准并写入日志，可逐步或整体撤销；本地通信仅绑定 127.0.0.1 并使用配对密钥认证。提供 Windows/Linux/macOS 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过浏览器扩展将网页聊天转为可执行本地操作的 agent，无需 API key
- 四档审批模式：逐行预览改动、删除/覆盖需按住确认、全部变更可撤销
- 自身可作为 MCP server，把任务转交给其他 agent（默认关闭）
- 密码样字符串脱敏，密钥与浏览器配置目录即使授权也不可访问

## 适用场景

- 让网页聊天整理本地文件夹、运行测试并修复代码
- 在 Blender 或 Roblox Studio 中按对话指令操作场景与脚本
- 把本地编码 agent 的任务转给浏览器中的聊天模型执行

## 场景标签

`AI 助手` `编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: your computer. ChatGPT, Gemini, claude.ai, Grok, DeepSeek and others can then
> L22: A small browser extension listens for the AI's requests, and a desktop app
> L95: |**Care**|Values that look like passwords and keys are masked before they reach a chat. Keys, credentials and brows

## 星数曲线

```mermaid
xychart-beta
    title "VoxDroid/Galamay 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 low · 依据 README sha `c962e4885785` · [字段定义](../../DATASET.md)*

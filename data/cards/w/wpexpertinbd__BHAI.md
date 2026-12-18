# wpexpertinbd/BHAI

⭐ 6 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/wpexpertinbd/BHAI) · [官网](https://www.biswashost.com) · 个人维护 · 中文 README

**本机运行的 AI 聊天与编码代理：每步操作需用户批准**

基于 Tauri 2 + Rust 的桌面应用，提供本地 AI 聊天与项目级编码代理：以文件夹为项目，AI 可读取/搜索文件（含 PDF/Office/图片文字），按六种权限模式编辑代码与执行命令，所有改动显示 diff、每步需批准。内置 llama.cpp 运行本地 GGUF 模型，也可接入各家 API 或把 Claude Code/Codex/Gemini CLI 作为聊天模型。提供 Chrome 扩展浏览器控制、MCP 连接器、SSH 服务器操作、IMAP 邮件草稿、语音输入（whisper，英语与孟加拉语）与图片生成。模型不捆绑，需自行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 llama.cpp，应用内从 Hugging Face 下载模型或加载已有 .gguf
- 六种权限模式控制 AI 的文件编辑与命令执行，每次改动显示 diff
- SKILL.md 格式技能与 Claude Code/Codex 插件互通导入导出
- MCP 连接器、SSH 服务器操作、Chrome 扩展浏览器控制

## 适用场景

- 在本地聊天或让 AI 读写测试项目文件夹中的代码
- 接入各家 API key 管理多模型对话
- 用 MCP/SSH/浏览器工具让 AI 执行需逐步批准的运维操作
- 离线环境下的语音输入与图片文字识别（支持孟加拉语）

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L3:  A free, open-source local AI chat and coding agent for macOS, Windows and Linux .
> L4:  The model runs on your own computer — chat with it, or let it read, edit and test a project folder,
> L50: - **Projects are folders.** BHAI sees a compact file tree plus your `AGENTS.md` / `CLAUDE.md`, and can list,

## 星数曲线

```mermaid
xychart-beta
    title "wpexpertinbd/BHAI 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-14 6 → 2026-12-18 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `8eaec0034aed` · [字段定义](../../DATASET.md)*

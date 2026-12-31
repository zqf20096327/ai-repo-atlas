# HaraldBregu/kucedr

⭐ 13 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/HaraldBregu/kucedr) · [官网](https://kucedr.com) · 个人维护

**开源跨平台个人 AI agent，本地模型或自带 API key 运行**

基于 Electron 的桌面 AI agent 应用，覆盖 macOS、Windows、Linux。用户指定项目文件夹后可让 agent 整理文件、检索已索引文档、搜索网页、编辑 Markdown、修改代码并运行命令；支持工作区隔离、多 bot 团队、语音/图像/音乐/视频模型独立选择、定时任务与 webhook 触发、插件与 MCP 服务器扩展。数据默认存本地并加密，模型侧可运行本地模型（如 Ollama 插件）或配置托管服务商 API key。构建未签名，首次启动需手动放行。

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

- 工作区隔离文件、会话、浏览器会话与定时任务
- 多 bot 管理，可运行于模型或 Claude Code/Codex 等编码 agent
- 语音、图像、音乐、视频模型独立于聊天模型选择
- 插件、技能与 MCP 服务器扩展机制

## 适用场景

- 把会议记录整理成简报并与 PDF 对比
- 让 agent 检查仓库、做针对性修改并运行测试
- 本地运行模型处理私人文档
- 按计划或 webhook 自动执行例行任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  An open-source AI agent for macOS, Windows, and Linux.
> L18: Give Kucedr a project folder and ask it to turn meeting notes into a brief, compare the brief
> L68: 2. Install a model provider plugin, such as Ollama, OpenAI, or Anthropic.

## 星数曲线

```mermaid
xychart-beta
    title "HaraldBregu/kucedr 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c9eba6090f1f` · [字段定义](../../DATASET.md)*

# guaardvark/guaardvark

⭐ 443 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/guaardvark/guaardvark) · [官网](https://guaardvark.com) · 个人维护

**自托管 AI 工作室：本地 GPU 上生成多媒体、跑 RAG 与桌面智能体**

在用户自有显卡上运行的自托管 AI 工作室，功能包括文件问答（答案标注来源文档）、15 个视频模型生成、图片/音乐/语音生成、角色 LoRA 训练（5 张照片即可）、拥有独立 Ubuntu 桌面的屏幕/浏览器智能体，以及最多 20 个 agent 分工处理同一仓库的 coding swarm。通过 MCP 将 50+ 工具暴露给 Claude Code、Cursor 等编码 agent。提供 Linux 一键脚本、pip 包、Docker、Windows 与 Apple Silicon 路径，另有 Android 应用远程渲染。无遥测，可断网运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个视频模型与图片/音乐/语音生成，本地下载保留在磁盘
- 文件问答带来源标注，`guaardvark search` 显示匹配段落与分数
- 桌面 agent 拥有独立 Ubuntu 桌面，可观看与随时停止
- MCP server 提供 50+ 工具与 31 个技能，供 Claude Code/Cursor 等调用

## 适用场景

- 在本地 GPU 上与自己的 PDF/表格/代码问答
- 用文字提示生成视频、图片、歌曲并训练角色 LoRA
- 让 coding swarm 多 agent 协作改一个仓库
- 通过 MCP 在 Claude Code/Cursor 窗口里直接调用本地生成能力

## 场景标签

`多智能体` `浏览器自动化` `GUI 自动化` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The self-hosted AI studio.** Make video, pictures, songs and voices, chat with your own files, and put agents to w
> L62: Drop in PDFs, Word files, spreadsheets or code and ask about them. Answers name the document they came from, and `g
> L82: Claude Code, Codex, Cursor, Grok, Gemini CLI and others can use your Guaardvark over MCP, so you can ask for "a mus

## 星数曲线

```mermaid
xychart-beta
    title "guaardvark/guaardvark 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 366 --> 450
    line [373, 377, 381, 382, 386, 388, 395, 402, 403, 406, 411, 412, 414, 421, 424, 427, 429, 430, 437, 443]
```

2026-12-01 373 → 2026-12-31 443（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7228f7295552` · [字段定义](../../DATASET.md)*

# Cassette-Editor/oh-my-cassette

⭐ 209 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Cassette-Editor/oh-my-cassette) · [官网](https://cassette-editor.github.io/oh-my-cassette/) · 组织维护 · 中文 README

**给 AI 编程代理接入 Cassette 视频剪辑工具的 MCP 插件**

Cassette 桌面应用的配套插件：桌面应用在本机通过 cassette-mcp 命令提供剪辑工具，本仓库把这些工具以 MCP 服务器和技能的形式注册到 Claude Code、Codex、OpenCode、Hermes 等代理宿主，用户用自然语言下达导入、剪辑、修改、导出指令。工具按账号经 Cassette 云端执行；文件留在本地不转码上传，导出存入 Cassette 导出目录。依赖 0.4.0 以上桌面应用并登录账号，仅支持 Apple Silicon Mac（macOS 15+）与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器加技能方式向代理宿主注册 Cassette 剪辑工具
- 支持 Claude Code、Codex、OpenCode、Hermes 及任意 stdio MCP 宿主
- 文件以绝对路径本地导入，代理侧不转码不上传
- Cassette 按启动程序逐一授权，并记住允许或拒绝的记录

## 适用场景

- 在 Claude Code 会话里把多段素材剪成带标题的短视频
- 用一句话修改已有的剪辑方案并导出 MP4
- 把剪辑结果链接在 Cassette 编辑器中打开审阅

## 场景标签

 · 领域:视频剪辑/AI 代理工具链

## 证据(README 行号)

> L5:  Edit video by talking to the Cassette agent from Claude Code, Codex, OpenCode or Hermes.
> L6:  A plugin for the Cassette desktop app: the app serves the editing tools on your computer, and this adds them, with 
> L63: - **The tools are Cassette's.** The Cassette app serves them, as the account signed in to it, through its `cassette

## 星数曲线

```mermaid
xychart-beta
    title "Cassette-Editor/oh-my-cassette 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 208 --> 222
    line [219, 218, 219, 220, 221, 218, 217, 219, 218, 214, 213, 209, 209]
```

2026-11-25 219 → 2026-12-24 209（-10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `324947341cce` · [字段定义](../../DATASET.md)*

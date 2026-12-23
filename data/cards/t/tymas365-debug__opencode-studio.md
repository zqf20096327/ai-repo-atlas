# tymas365-debug/opencode-studio

⭐ 3 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tymas365-debug/opencode-studio) · [官网](https://tymas365-debug.github.io/opencode-studio/) · 个人维护 · 中文 README

**OpenCode 的桌面 GUI 客户端：语音播报、问题卡片与会话搜索**

围绕本地 OpenCode 服务的桌面 GUI 客户端，定位为终端之外的补充窗口，不替代 OpenCode 本身。功能覆盖流式聊天（含推理与工具调用）、把 agent 的提问渲染为带选项的卡片、全量会话历史搜索、逐会话 token/费用面板、内置浏览器面板与可让 agent 操作页面的插件、多模型并行运行（各自使用项目副本隔离写入）、语音朗读与听写（Gemini Live 云端、Piper 本地回退）。安装包面向 Windows，可从源码用 npm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 提问渲染为单选/多选/是否/自由文本卡片，回答直接回传会话
- 语音朗读与听写：Gemini Live 云端优先，断网时本地 Piper 回退
- 全量会话历史搜索，不限于最近 50 条标题
- 多模型 multi-run：每个模型在独立项目副本中运行，互不覆盖

## 适用场景

- 想用语音听 agent 的回答并用口述代替打字
- 把 OpenCode agent 的提问以卡片形式一键作答
- 检索和回看全部历史会话
- 让多个模型并行处理同一任务并对比差异

## 场景标签

`编码 Agent` `语音合成` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L9: **Hear your agent's answers, answer its questions in one click, and find any conversation again.** OpenCode Studio i
> L11: Studio does not replace OpenCode. It shows the real thing: messages, tool calls, tokens, sessions and checks come f
> L56: 1. Have **OpenCode** installed and working in a terminal - it is the only dependency.

## 星数曲线

```mermaid
xychart-beta
    title "tymas365-debug/opencode-studio 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `16a9a8e5a5f7` · [字段定义](../../DATASET.md)*

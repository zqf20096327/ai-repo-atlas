# alenissacsam-2/keepfold

⭐ 3 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/alenissacsam-2/keepfold) · [官网](https://github.com/alenissacsam-2/keepfold/releases/latest) · 个人维护

**本地 Markdown 跨应用 AI 记忆库：各 AI 应用共享上下文**

Keepfold 是一个运行在用户电脑上的 AI 应用记忆层：把用户在各 AI 应用中的对话、决定、偏好自动保存为所选拌文件夹内的纯 Markdown 笔记，通过 MCP 让 Claude、Cursor、Codex、Gemini CLI 等应用读取与写入，使新会话能继承已有上下文。内置 Chat 可基于本地模型回答笔记相关问题并给出来源引用，另含学习复习、3D 笔记图谱、浏览历史管理等功能。Windows/macOS(Ubuntu) 提供安装包，MIT 许可，Beta 阶段，无账号无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 与 hook 将上下文注入 Claude Code、Codex CLI、Gemini CLI 等应用的每次会话开头
- 记忆以用户所选拌文件夹中的纯 Markdown 文件存储
- 内置本地模型 Chat，回答时列出引用的笔记页面
- 按应用配置档案控制各 AI 应用可见的内容范围

## 适用场景

- 多个 AI 应用间共享项目背景、决定与编码偏好，避免重复告知
- 基于自己的笔记与聊天记录提问并获得带来源引用的回答
- 整理考试复习计划与错题
- 导入旧 ChatGPT 聊天与浏览历史并控制隐私可见范围

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12: **Keepfold is a memory for your AI apps that lives on your own computer: the AI apps you connect, such as Claude, C
> L38: - **The AI apps you connect get your context.** Connect an app once, in a click. Keepfold plugs in through MCP, the
> L39: - **It answers from your own data.** The app's Chat answers questions about your notes, chats and browsing, with so

## 星数曲线

```mermaid
xychart-beta
    title "alenissacsam-2/keepfold 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-02 4 → 2026-12-05 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `a2ade9e7e123` · [字段定义](../../DATASET.md)*

# QoderAI/Qoderian

⭐ 35 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/QoderAI/Qoderian) · [官网](https://qoderai.github.io/Qoderian/docs/introduction) · 组织维护 · 中文 README

**把 Qoder CLI 嵌入 Obsidian 库的 AI 协作插件**

Obsidian 插件，通过 @qoder-ai/qoder-agent-sdk 驱动 qodercli 子进程，把笔记库作为 agent 的工作目录。功能包括侧栏流式对话、@ 引用笔记入上下文、选中文本的 Inline Edit（带 diff 预览）、斜杠命令与 skills、权限模式切换、MCP 服务器接入、多会话标签与子代理渲染。仅支持桌面端（macOS/Linux/Windows），要求 Obsidian v1.7.2+ 并登录本地 Qoder CLI；Qoder 是唯一集成，无 provider 注册表或路由层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话中读取、写入、编辑、搜索库内文件，多步工作流开箱可用
- Inline Edit 原地改写选中文本并带接受前 diff 预览
- 通过 MCP（stdio/SSE/HTTP）接入外部工具，应用内配置
- 多会话标签，支持 resume、fork、rewind 与子代理内联渲染

## 适用场景

- 在 Obsidian 里让 agent 直接整理、改写、总结笔记
- 用 @ 引用把多篇笔记带入上下文进行问答
- 以权限模式控制 agent 对库文件的读写与 shell 执行

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: An Obsidian plugin that embeds Qoder CLI (`qodercli`) in your vault. Your vault becomes the agent's working director
> L15: - **Agentic chat** — qodercli streams responses into the sidebar and reads, writes, edits, and searches files in yo
> L204: Qoderian drives qodercli through `@qoder-ai/qoder-agent-sdk@^1.0.41`; `custom-spawn.ts` only handles Obsidian/Elec

## 星数曲线

```mermaid
xychart-beta
    title "QoderAI/Qoderian 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-18", "2026-12-25"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-26 33 → 2026-12-25 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `6352d56a1828` · [字段定义](../../DATASET.md)*

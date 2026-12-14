# oratis/LISA

⭐ 244 · TypeScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/oratis/LISA) · [官网](https://meetlisa.ai) · 组织维护 · 中文 README

**开源个人 AI 助手：规划、写作、知识库与编码代理协调**

面向个人用户的 AI 助手，覆盖日程规划、写作草稿、个人知识库（链接保存、文章/视频字幕摄取、wiki 搜索）与编码代理协调。提供 Mac 应用（DMG）、CLI/自托管 Web（Node 22.19+）和 iOS 客户端三条入口，也可使用托管的 LISA Cloud。记忆与身份以本地文件（~/.lisa）持久化，内置 Warden 审批机制限制任务副作用；本地工具需 Mac 在线可达，云与 Mac 为独立实例、数据不自动同步。MIT 许可。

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

- 支持 Anthropic、OpenAI、Gemini、OpenAI 兼容服务与本地模型（Ollama/LM Studio）
- 22 个只读本地连接器：文档、任务、日历、邮件与设计工具（含 Obsidian、Feishu）
- Fleet 并行运行多个 Claude Code/Codex 任务，各自 worktree 与 OS 沙箱
- SOUL/DESIRES/HEARTBEAT 文件机制实现持久身份、自主任务与反思

## 适用场景

- 在一台 Mac 上规划日程、起草消息并积累个人知识库
- 并行管理多个编码代理任务并审批每一步编辑
- 通过 iOS 端随时访问家中可达的 Mac 助手

## 场景标签

`AI 助手` `编码 Agent` `知识库管理` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L14: **An open-source AI Personal Assistant for planning, writing and personal knowledge.** Plan a day, draft a message,
> L61: - **Run coding agents in parallel, on this Mac or a paired one.** Control observes Claude Code, Codex, Cursor CLI, 

## 星数曲线

```mermaid
xychart-beta
    title "oratis/LISA 星数(近 12 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-14"]
    y-axis "stars" 172 --> 250
    line [178, 204, 216, 222, 223, 228, 229, 228, 242, 243, 244, 244]
```

2026-11-15 178 → 2026-12-14 244（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2762a0ce6871` · [字段定义](../../DATASET.md)*

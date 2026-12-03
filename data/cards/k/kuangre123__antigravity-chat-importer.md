# kuangre123/antigravity-chat-importer

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kuangre123/antigravity-chat-importer) · 个人维护 · 中文 README

**把 Claude Code/Codex 本地对话导入 Google Antigravity 的插件**

以 Antigravity 插件与 Skill 形式提供的 Python 工具：只读扫描本地 Claude Code/Desktop 与 Codex CLI/Desktop 的 JSONL 会话日志，自动过滤审查 hook 与子任务 rollout，按 4 级规则（精确路径、Git worktree/remote、子目录向上归属、搬家兜底别名）匹配 Antigravity 项目；通过 state.json 增量去重，支持 handoff/empty/archive-only 三种导入模式，导出 transcript.md 与 handoff.md 归档。经 Antigravity 官方 ConversationService API 创建对话，支持 scan 预检列出缺失项目。MIT 协议，Python 3.10+ 零第三方依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读扫描本地 Claude/Codex JSONL 日志并自动去噪
- 4 级项目匹配含 Git worktree 还原与路径别名映射
- 三种导入模式：上下文交接、零 Token 空对话、纯离线 Markdown 归档
- 通过官方 ConversationService 导入并去重

## 适用场景

- 把 Claude Code 历史排查会话迁移到 Antigravity 继续推进
- 定时增量同步每日新增对话
- 在任意外部终端离线导出对话为 Markdown 归档

## 场景标签

 · 领域:开发者工具/AI 编码工作流

## 证据(README 行号)

> L11: **Antigravity Chat Importer** 是一个标准的 Antigravity 插件与 Skill（`/import-chats`），它能够：
> L17: - **官方 API 合规导入**：通过 Antigravity 官方 `ConversationService` 倒序创建对话，保证你最近活跃的对话排在侧边栏最上方，点开即可接着聊。
> L131: - **纯本地运行**：所有解析与归档完全在本机完成，不向任何第三方上传数据。

## 星数曲线

```mermaid
xychart-beta
    title "kuangre123/antigravity-chat-importer 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-03"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-03 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ae5615eb6d72` · [字段定义](../../DATASET.md)*

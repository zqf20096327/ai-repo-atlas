# QuoteMem/QuoteMem

⭐ 90 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/QuoteMem/QuoteMem) · [官网](https://quotemem.github.io/QuoteMem/) · 组织维护 · 中文 README

**给 AI agent 的本地长期记忆 MCP 服务器：引用原文可审计**

以本地 MCP 服务器形式为 AI 编程助手等工具提供共享的长期记忆库。保存条目须在源消息中匹配到原文引用；更新时旧版本被标记为过去并保留链接；遗忘操作支持部分句子屏蔽且有确认流程。默认通过阿里云百炼调用 DeepSeek 做对话与复核、Qwen 做嵌入，也可换 OpenAI 兼容端点或本地嵌入。数据存储留在本地，默认遮蔽密钥、邮箱与电话号码；提供 npm 全局安装、pip 安装与免终端的 Windows/macOS 桌面应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条记忆保留来源原文引用，需至少一处匹配才保存
- 更新保留旧版本并保持链接，形成时间线历史
- 本地 MCP 服务器，兼容 Claude Code、Cursor 等任意 MCP 客户端
- 遗忘支持半句屏蔽、列出影响范围并等待确认

## 适用场景

- 让多个 AI 编程工具共享同一份本地记忆库
- 需要回溯每条记忆原始出处时使用
- 要求旧记忆版本不被覆盖、遗忘不可逆的场景
- 导入 ChatGPT/Claude/Telegram 历史聊天建立记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L87: ## How QuoteMem saves a memory
> L157: QuoteMem also works with Codex CLI, Gemini CLI, Cline, goose, OpenCode,
> L159: any MCP client.
> L202: The default preset uses DeepSeek for chat and review and Qwen for embeddings,

## 星数曲线

```mermaid
xychart-beta
    title "QuoteMem/QuoteMem 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 18 --> 96
    line [24, 31, 32, 29, 28, 38, 43, 46, 58, 73, 84, 90, 90]
```

2026-12-04 24 → 2027-01-02 90（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fbf771a61d56` · [字段定义](../../DATASET.md)*

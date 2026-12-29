# jkdodin2003/codex-session-finder

⭐ 7 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/jkdodin2003/codex-session-finder) · 个人维护 · 中文 README

**Windows 本地搜索 Codex 与 Antigravity 历史会话并接续**

面向 Windows 的本地工具，读取 OpenAI Codex 与 Google Antigravity（Gemini）在本机的会话记录，用 SQLite FTS5 trigram 分词建立独立全文索引，支持单字符级中文/英文检索、按来源与项目目录筛选、预览与本地收藏，并通过深链或 Windows Terminal 中的 `codex resume` / `agy` CLI 跳回原会话。以只读模式打开原数据库，界面仅绑定回环地址并提供随机会话令牌。需要本机已有对应记录才有内容可搜；恢复会话需 Windows Terminal 与对应 CLI。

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

- SQLite FTS5 trigram 全文检索，支持单字符/短词查询
- 双源（Codex + Antigravity）统一搜索与项目筛选
- 只读模式（mode=ro、query_only=ON）打开原数据库
- 深链/CLI 一键跳回原会话并接续

## 适用场景

- 在大量本地 Codex 对话中找回较早的会话
- 按对话正文中的关键词定位历史问题与答案
- 找到会话后在终端里直接 resume 继续工作

## 场景标签

 · 领域:开发者工具/会话检索

## 证据(README 行号)

> L10: > **Windows 本地双引擎历史会话秒搜神器**：同时检索 **OpenAI Codex** 与 **Google Antigravity（Gemini）** 的全部历史对话正文（支持单字/短词 FTS5 全文搜索），一键跳
> L15: CodeX 项目查找器是一款 Windows 本地工具，帮你同时找回保存在本机的 **Codex** 与 **Google Antigravity（Gemini 反重力）** 对话。项目多、聊天多时，有些较早的对话可能不容易在原界
> L25: - **只读与无损迁移**：以 SQLite 只读模式（`mode=ro`、`query_only=ON`）读取本机记录，创建独立搜索索引；已有旧版 `search.sqlite` 升级后自动保留原 Codex 记录与收藏，不会发

## 星数曲线

```mermaid
xychart-beta
    title "jkdodin2003/codex-session-finder 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-27 7 → 2026-12-29 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8f7ffd436af3` · [字段定义](../../DATASET.md)*

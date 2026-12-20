# zhuchongba-01/AgentSessionManager

⭐ 28 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/zhuchongba-01/AgentSessionManager) · [官网](https://www.wallpaper26.top/) · 个人维护 · 中文 README

**为本地编码 Agent 用户提供会话浏览、检索与安全清理的桌面工具**

基于 Tauri 的桌面应用，解析 14 种本地编码 Agent（Codex、Claude Code、Gemini CLI 等）的会话存储文件，提供按 Agent/项目/时间分组的会话列表、两段式思维链结构化阅读、基于 SQLite FTS5 的跨会话全文检索、Markdown 导出，以及带路径边界校验的永久清理功能。全部处理在本机离线完成，不修改各 Agent 原始存储格式；通过 Releases 安装包分发，支持 Windows 与 Linux。删除操作不可恢复，建议先导出备份。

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

- 原生解析 14 种本地编码 Agent 的会话记录、父子代理谱系与项目目录绑定
- SQLite FTS5 跨会话正文检索，关闭开关即删除索引文件
- 清理流程含 NTFS 重解析点/符号链接防越界校验，声明不触碰项目工作目录
- 支持导出 .md 与路径胶囊定位

## 适用场景

- 集中浏览和检索多个本地编码 Agent 的历史会话
- 清理磁盘上的旧会话记录并保留项目目录安全
- 导出重要 Agent 对话为 Markdown 备份

## 场景标签

 · 领域:开发者工具/Agent 会话管理

## 证据(README 行号)

> L5: **面向 14 种本地编码 Agent 的一站式桌面会话浏览、结构化阅读、全文检索与安全清理工具**
> L27: - 🔍 **十四种编码 Agent，一站式纳管**：原生解析 **Codex、Claude Code、Gemini CLI、GitHub Copilot、DeepSeek Harness、WorkBuddy、CodeBuddy、K

## 星数曲线

```mermaid
xychart-beta
    title "zhuchongba-01/AgentSessionManager 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-12", "2026-12-16", "2026-12-20"]
    y-axis "stars" 15 --> 29
    line [16, 17, 18, 21, 22, 24, 25, 26, 27, 28, 28]
```

2026-11-21 16 → 2026-12-20 28（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `461bdb1f2b46` · [字段定义](../../DATASET.md)*

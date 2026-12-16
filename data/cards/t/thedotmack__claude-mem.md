# thedotmack/claude-mem

⭐ 122,973 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编码 Agent 提供跨会话持久记忆的插件**

Claude-Mem 在编码 Agent 工作时运行一个记录型 Agent，将观察内容以 AI 压缩存入本地 ~/.claude-mem，下一会话注入分层索引并按需拉取细节。通过 npx 安装器或 Claude Code 插件市场接入 14+ 个 Agent（Claude Code、Codex、Cursor、OpenCode 等）；部分 Agent 仅支持记忆搜索。提供本地 My Work 页面管理请求/规则/回顾，Cloud Sync 为可选付费项（30 天试用，$12/月），npm -g 安装仅装 SDK 不注册 hooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,265 位贡献者
- 涨星:近 1 天 **+217**(自 20261016 起算)
- 安装:npm 包 `claude-mem` 月下载 64,341
- 平台:— · 协议:MCP

## 能力要点

- 旁路记录 Agent 自动捕获会话观察并压缩注入后续会话
- 支持 Claude Code、Codex、Cursor、OpenCode 等 14+ Agent，部分仅搜索
- 本地记忆存储 ~/.claude-mem，Cloud Sync 为可选购（$12/月）
- My Work 本地页面：请求跟踪、规则沉淀、mem-search 三步检索

## 适用场景

- 让 Claude Code 新会话延续上次的工作上下文
- 跨多个编码 Agent 查找历史会话记录
- 团队共享部分工作上下文（TeamBrain）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L104:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L111: npx claude-mem install
> L211: - 🧠 **The next session starts where the last one left off.** Each session opens with a compact index of past obser

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 117156 --> 123501
    line [117684, 117981, 118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973]
```

2026-11-17 117,684 → 2026-12-16 122,973（+5,289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `67c72d88cb6d` · [字段定义](../../DATASET.md)*

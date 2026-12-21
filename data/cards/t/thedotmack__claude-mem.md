# thedotmack/claude-mem

⭐ 123,571 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护 · 中文 README

**给编码 Agent 提供跨会话持久记忆：自动记录、压缩并在下次会话注入上下文**

为编码类 Agent（Claude Code、Codex、Cursor、OpenCode 等 13+ 个）提供跨会话记忆的基础设施：一个伴随 Agent 在会话中记录观察，经 AI 压缩后在下次会话注入上下文索引，按需展开细节。安装器发现本机 Agent 并注册钩子，本地 worker 服务承载记忆，数据存于 ~/.claude-mem。提供 My Work 网页视图（请求列表、焦点领域、规则管理）、三步式记忆搜索、截图保存与 <private> 隐私块剔除。npm 全局安装只含 SDK，需用 npx 安装器或插件市场命令注册钩子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 100,265 位贡献者
- 涨星:近 1 天 **+217**(自 20261016 起算)
- 安装:npm 包 `claude-mem` 月下载 64,341
- 平台:— · 协议:MCP

## 能力要点

- 伴随 Agent 自动记录会话观察，下次会话以分层索引注入上下文
- 支持 Claude Code/Codex/Cursor/OpenCode 等 13+ Agent，部分仅提供记忆搜索
- My Work 网页视图：请求队列、焦点领域、规则建议与审查卡片
- <private> 块在存储、搜索与同步前剔除；云同步为可选的 30 天试用后 $12/月

## 适用场景

- 新会话不用重新读文件、重问已解决的问题
- 自然语言检索既往项目历史中做过的工作
- 团队通过 TeamBrain 共享工作清单与发现

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L46:  Your coding agent forgets everything between sessions. Claude-Mem remembers for it.
> L104:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L215: - 🧠 **The next session starts where the last one left off.** Each session opens with a compact index of past obser

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 118349 --> 124045
    line [118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571]
```

2026-11-22 118,823 → 2026-12-21 123,571（+4,748）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `78189ddb1a73` · [字段定义](../../DATASET.md)*

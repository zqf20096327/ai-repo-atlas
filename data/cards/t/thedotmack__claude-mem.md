# thedotmack/claude-mem

⭐ 123,233 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**给编码 Agent 提供跨会话持久记忆的插件**

在编码 Agent 旁运行一个记录型 worker：会话中的操作被压缩为观察记录存入本机 ~/.claude-mem，下次会话自动注入上下文索引，并按需检索详情。通过 npx 安装器或插件市场接入 13+ 个 Agent（Claude Code、Codex、Cursor、OpenCode 等），部分 Agent 仅支持记忆检索。提供本地 Web 工作台（请求、焦点区、规则管理），Cloud Sync 为可选付费服务（30 天试用后 $12/月），隐私块与遥测可关闭。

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

- 旁路 Agent 自动记录会话并压缩为观察，下一会话自动注入上下文
- 支持 13+ 编码 Agent 接入，部分仅提供记忆搜索
- 本地 Web 工作台：请求列表、焦点区、可批准的 My Rules
- <private> 块在存储与同步前移除敏感内容，遥测可禁用

## 适用场景

- 让 Claude Code 新会话延续上次会话的修复记录与决策
- 多设备间同步 Agent 工作记忆
- 在 Web 界面查看各 Agent 正在处理的请求与待办

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L104:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L211: - 🧠 **The next session starts where the last one left off.** Each session opens with a compact index of past obser

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 117718 --> 123734
    line [118219, 118425, 118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233]
```

2026-11-19 118,219 → 2026-12-18 123,233（+5,014）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `998a8f29db0c` · [字段定义](../../DATASET.md)*

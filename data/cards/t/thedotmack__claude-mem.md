# thedotmack/claude-mem

⭐ 124,130 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编程 agent 提供跨会话持久记忆的插件与 MCP 服务**

Claude-Mem 在编程 agent 工作时运行一个旁路记录 agent，把会话中的操作压缩存储，下次会话开始时注入相关上下文索引，需要时再拉取细节。支持 Claude Code、Codex、Cursor、OpenCode 等 13+ 个 agent，部分工具（Copilot CLI、Goose、Roo Code、Warp、Zed、Amp）仅支持记忆搜索而不记录会话。通过 npx 安装或 Claude Code 插件市场安装；记忆默认保存在本地 ~/.claude-mem，提供可选的 30 天试用云同步（续费 $12/月），遥测默认开启可关闭。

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

- 旁路 agent 记录会话并压缩为可检索记忆
- 通过 MCP server 供本地 stdio 或托管 HTTP 接入任意客户端
- 支持 Claude Code 插件市场与多 agent --ide 安装
- OpenClaw 网关一键安装与零依赖 Lite 插件

## 适用场景

- 让编程 agent 在新会话继续上次未完成的上下文
- 多个 agent 客户端共享同一份项目记忆
- 跨设备同步 agent 工作记忆（云同步）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L105:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L215: Coming from another agent, workflow tool, or SDK? Every integration below talks to the same Claude-Mem memory — ei

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 119561 --> 124545
    line [119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571, 123723, 123855, 123959, 124039, 124130]
```

2026-11-27 119,976 → 2026-12-26 124,130（+4,154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ed10c17bcfec` · [字段定义](../../DATASET.md)*

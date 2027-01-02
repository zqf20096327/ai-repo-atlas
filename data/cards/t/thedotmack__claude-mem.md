# thedotmack/claude-mem

⭐ 124,785 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为编码 agent 提供跨会话持久记忆的插件工具**

Claude-Mem 通过旁路记录 agent 在会话中的操作，经 AI 压缩为观察索引，在下一次会话开始时注入相关上下文。支持 Claude Code、Codex、Cursor、OpenCode 等 13+ 个 agent，其中 Copilot CLI、Goose、Roo Code、Warp、Zed、Amp 仅可搜索记忆而不记录会话。安装后通过 hooks 与 worker 服务运行，记忆默认存于本机 ~/.claude-mem，提供可选 30 天试用后 $12/月的 Cloud Sync（$12/月），支持 MCP 客户端接入（本地 stdio 或托管 HTTP）。数据与遥测可通过环境变量关闭。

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

- 旁路 agent 记录会话观察并在后续会话注入相关上下文
- 覆盖 Claude Code、Codex、Cursor、OpenCode 等多个 agent 的安装器
- 通过本地 stdio 或托管 HTTP 端点接入任意 MCP 客户端
- 记忆默认存于本机，Cloud Sync 与遥测均为可选项并可关闭

## 适用场景

- 让编码 agent 在新会话中延续上一会话的修复记录与决策
- 在多个 agent 工具间共享同一份项目记忆
- 团队场景下通过 TeamBrain 邀请链接共享记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L107:  Every new session, your agent starts from zero. It re-reads the same files, re-asks the same questions, and walks
> L109:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L221: Coming from another agent, workflow tool, or SDK? Every integration below talks to the same Claude-Mem memory — ei

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 121210 --> 125110
    line [121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571, 123723, 123855, 123959, 124039, 124130, 124224, 124314, 124544, 124656, 124785, 124785]
```

2026-12-04 121,535 → 2027-01-02 124,785（+3,250）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d0d61fbe9c47` · [字段定义](../../DATASET.md)*

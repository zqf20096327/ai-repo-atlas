# thedotmack/claude-mem

⭐ 123,855 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护

**为 AI 编码 agent 提供跨会话持久记忆的插件工具**

Claude-Mem 在编码 agent 工作时运行一个记录 agent，将每个会话中发生的事情压缩为观察记录，下次会话开始时注入紧凑的过往观察索引，按需展开细节。支持 Claude Code、Codex、Cursor、OpenCode 等 13+ 个 agent；部分 agent（Copilot CLI、Goose、Roo Code、Warp、Zed、Amp）仅支持记忆搜索、不录制会话。提供本地 worker 与 My Work 网页面板、mem-search 三步检索、Cloud Sync 订阅（$12/月）与 <private> 隐私过滤。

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

- 会话观察自动捕获、压缩并注入下一次会话
- 支持 13+ 编码 agent，安装器自动发现本机 agent
- My Work 本地面板：焦点区、请求列表、审查卡、规则管理
- mem-search 分三步（索引/时间线/详情）按需消耗 token

## 适用场景

- 让 Claude Code 新会话直接延续上一个会话的上下文
- 跨多个 agent 统一检索项目历史工作记录
- 团队共享 agent 工作清单与发现（TeamBrain 可选）

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L104:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L215: - 🧠 **The next session starts where the last one left off.** Each session opens with a compact index of past obser

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 118568 --> 124335
    line [119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442, 123571, 123723, 123855]
```

2026-11-24 119,048 → 2026-12-23 123,855（+4,807）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7a3d7254ee33` · [字段定义](../../DATASET.md)*

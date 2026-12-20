# thedotmack/claude-mem

⭐ 123,442 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/thedotmack/claude-mem) · [官网](https://claude-mem.ai) · 个人维护 · 中文 README

**为编程 agent 提供跨会话持久记忆的插件工具**

Claude-Mem 在用户的编程 agent 旁边运行一个记录型 agent，把会话中的操作压缩为观察记录存入本地 ~/.claude-mem，下次会话注入相关上下文。安装器自动发现机器上的受支持 agent 并注册 hooks 与 worker 服务；本地 worker 提供 My Work 页面（请求列表、focus 区域、规则管理、记忆搜索）。支持 13+ 个 agent 接入，部分 agent 仅支持记忆搜索而不记录会话；Cloud Sync 为可选订阅服务（30 天试用后 $12/月），数据默认保存在本机。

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

- 会话观察自动记录并压缩为分层索引，按需拉取详情
- npx 一条命令安装器自动发现并配置多个 agent
- mem-search 技能按 index/timeline/details 三步检索项目历史
- <private> 块在存储、搜索和同步前被移除

## 适用场景

- 让编程 agent 记住上次会话修复过的问题和决定
- 在本地查看各 agent 的待办请求与工作状态
- 团队共享部分工作记忆与连接的应用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L104:  Claude-Mem runs a second agent beside it that takes notes while it works. The next session starts with a short in
> L108: **Installing for someone as an AI agent?** If the user is available, run `npx claude-mem install --setup browser` 
> L114: The installer finds the agents on your machine and asks which ones to set up. Then just start working: observation

## 星数曲线

```mermaid
xychart-beta
    title "thedotmack/claude-mem 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 118142 --> 123923
    line [118623, 118823, 119048, 119329, 119760, 119976, 120203, 120399, 120645, 120950, 121297, 121535, 121755, 121869, 122000, 122159, 122398, 122536, 122626, 122733, 122829, 122973, 123054, 123233, 123330, 123442]
```

2026-11-21 118,623 → 2026-12-20 123,442（+4,819）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc2988aea8ba` · [字段定义](../../DATASET.md)*

# doronp/gitmemory

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/doronp/gitmemory) · 个人维护

**为 AI agent 提供基于 git 的逐字节转录记忆与检索**

监视 agent 的转录文件，把每个新增字节作为连续片段提交进本地 git 仓库，用 contiguity 校验和哈希摘要证明记录无缺口，再建 SQLite FTS5 索引供 recall 查询，返回带字节偏移的原始对话轮。运行时不调用 LLM、不联网、核心零依赖，支持 claude-code 与 pi 两类 agent 的监视配置，可选 Datasette 只读仪表盘与 systemd/LaunchAgent 常驻服务。需要 Python 3.13+ 和 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转录逐字节入 git，verify 命令输出连续性校验结果
- recall 检索基于 BM25/SQLite FTS5，运行时无 LLM、无网络调用
- push 前强制经过不可覆盖的脱敏门
- 可选 Claude Code 插件与 /gitmemory:recall 技能

## 适用场景

- agent 上下文压缩后找回被丢弃的对话原文
- 本地留存 agent 会话历史并按项目检索
- 以只读仪表盘浏览 agent 记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: the window. gitmemory copies each new byte of the transcript into a local git
> L23: searchable. It has no LLM, makes no network calls, and its core has no
> L87: gitmemory watch                  # tail the roots, capture what grew, commit

## 星数曲线

```mermaid
xychart-beta
    title "doronp/gitmemory 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `ea0f954be084` · [字段定义](../../DATASET.md)*

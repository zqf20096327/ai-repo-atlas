# jo-inc/pi-mem

⭐ 82 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/jo-inc/pi-mem) · [官网](https://www.npmjs.com/package/@jo-inc/pi-mem) · 组织维护

**为 pi 编码 agent 提供纯 Markdown 持久记忆与语义检索**

pi-mem 是 pi 编码 agent 的记忆扩展：在 `~/.pi/agent/memory/` 下以纯 Markdown 文件组织长期事实、每日追加日志、待办 scratchpad 与 LLM 自建笔记，并提供 memory_write/read/search 等模型可调用工具。通过可配置的上下文注入模式（system/bootstrap/full/off）将 MEMORY.md 压缩至约 3K token 保持提示缓存，按轮次追加检索块与近两日日志。支持环境变量与 .pi-mem.json 配置、git 自动提交（可选）、会话谱系查询（默认关闭）。通过 `pi install` 从 GitHub 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MEMORY.md/daily/SCRATCHPAD/notes 的纯 Markdown 记忆布局
- 三种上下文注入模式，system 模式压缩至约 3K token 并保持提示前缀可缓存
- memory_search 跨根目录、notes/ 与 daily/ 的大小写不敏感关键词检索
- 可选 git 自动提交与 opt-in 会话谱系工具

## 适用场景

- 让编码 agent 跨会话记住决策、偏好与持久事实
- 维护每日追加的会话日志与待办清单
- 在长对话中按需检索历史记忆并控制上下文体积

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8:  surprisingly useful daily memory for the pi coding agent
> L30: |`memory_write`|Write to `long_term` (MEMORY.md), `daily` (today's log), or `note` (notes/filename). Supports `appe
> L104: pi install git:github.com/jo-inc/pi-mem

## 星数曲线

```mermaid
xychart-beta
    title "jo-inc/pi-mem 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-29"]
    y-axis "stars" 77 --> 83
    line [78, 79, 78, 79, 81, 82, 82]
```

2026-10-27 78 → 2026-11-29 82（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `49667a8fff2a` · [字段定义](../../DATASET.md)*

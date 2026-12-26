# nethangabrielb/pi-vctx

⭐ 37 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nethangabrielb/pi-vctx) · [官网](https://www.npmjs.com/package/pi-vctx) · 个人维护

**为 Pi/OMP 编码 agent 会话提供缓存安全的上下文折叠扩展**

一个面向 @earendil-works/pi-coding-agent 与 Oh My Pi (OMP) 的 TypeScript 扩展，将 LLM 上下文窗口按操作系统虚拟内存的方式管理：以程序化方式折叠冷工具输出为紧凑句柄并写入本地磁盘文件，模型可通过 read_ref 工具按需读回；仅在前缀缓存盈亏计算或本地高水位阈值触发时批量刷新，以避免破坏 KV 前缀缓存。零配置自动从模型元数据推导预算与定价，支持环境变量覆盖，提供 /vctx 命令查看命中率、清单与固定钉扎状态。核心 src/core/ 不依赖 Pi，可在其他 harness 中复用。限制：默认仅折叠工具结果，消息与工具调用仍留在窗口内，极长会话中内置压缩仍会运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 LLM 程序化折叠：将冷工具输出替换为自描述句柄并写入 0600 权限的本地文件
- 单调批量驱逐保持字节级前缀不变，支持 API 盈亏门槛与本地固定 KV 高水位两种模式
- read_ref 工具按需分页读回归档内容并对活跃工件钉扎防抖动
- 每次响应记录 provider 缓存命中率遥测到 metrics.jsonl

## 适用场景

- 让 Pi/OMP 编码 agent 在数百轮长会话中持续运行而不频繁触发 LLM 压缩
- 使用托管 API 时降低缓存写入与计费 token 开销
- 使用本地模型时按高水位门槛管理上下文溢出

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Cache-safe Virtual Context Engine for `@earendil-works/pi-coding-agent` with a standalone, Pi-agnostic TypeScript co
> L9: `pi-vctx` treats the LLM context window like an OS virtual memory hierarchy governed by KV-prefix-cache economics:

## 星数曲线

```mermaid
xychart-beta
    title "nethangabrielb/pi-vctx 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 35 --> 38
    line [36, 37]
```

2026-12-25 36 → 2026-12-26 37（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3b5120ab9d3e` · [字段定义](../../DATASET.md)*

# asrithtanniru/macflock

⭐ 5 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/asrithtanniru/macflock) · [官网](https://macflock.asrithtanniru.dev) · 个人维护

**把闲置 Mac 组成分布式推理集群的菜单栏批处理队列**

用 Go 编写的 macOS 应用，常驻菜单栏，将局域网内多台 Apple Silicon Mac 组成一个 pull 式容错任务池：用户提交批量 embedding 或文本生成任务，空闲机器自动领取分片执行，机器被占用时约一秒内交还内存。模型经 Ollama 运行（embedding 与生成），可选 MLX 引擎做生成。提供租约、fencing、磁盘持久化等容错机制，并给出空闲触发、仅充电、内存下限等使用策略配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pull 式队列：空闲 Mac 从服务器领取任务分片，配合租约与 fencing 保证容错
- 空闲策略可配置：idle 分钟数、仅充电、电量下限、保留内存、过热暂停
- 双引擎：Ollama（embedding+生成）与可选 MLX（生成），异构 Mac 混合组池
- Bonjour 自动发现同网段 Mac，跨网络可用 Tailscale

## 适用场景

- 批量生成文档或文本块的 embedding 向量
- 批量跑 LLM prompts 得到 JSONL 结果
- 利用夜间闲置的多台 Mac 汇总算力跑推理任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Open-source batch inference across the Macs you already own.
> L190:  macflock submit ──▶ macflock server ◀── worker on each Mac (pulls work)
> L119: Each Mac runs models with **Ollama** (embeddings and text generation) and, if

## 星数曲线

```mermaid
xychart-beta
    title "asrithtanniru/macflock 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-16 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `3ec174f2e02d` · [字段定义](../../DATASET.md)*

# kai-1730441704/Tidekeep

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kai-1730441704/Tidekeep) · 个人维护 · 中文 README

**DSH 的本地优先长期记忆与上下文连续性套件**

面向 DeepSeek Harness 的记忆底座，由 3 个 Cordis 插件与 Python JSON-RPC Worker 组成：SQLite WAL + FTS5 全文索引存储，意图门控自动召回与 `dsh_memory_search` 主动补查，写入过滤去重、证据锚定压缩、KV-Cache 裁剪与级联遗忘。检索提供纯 CPU 的 FTS5 模式与 Qwen3 双 0.6B GPU 模式，附 doctor 体检、热备脚本与治理面板。适合用 DSH 做日常陪伴或长期工程开发的用户及需要记忆底座的框架开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQLite 单文件本地存储，WAL + FTS5 全文检索零外置数据库
- FTS5（L3）/ Embedding（L2）/ 双 0.6B（L0）三级部署与运行态自动回退
- 意图门控召回 + 写入过滤去重 + 级联遗忘，附治理面板与回滚
- doctor.py 体检、纯标准库热备脚本与 Trace 日志

## 适用场景

- 新开会话时自动找回之前敲定的项目约定与偏好
- 长对话压缩后保持上下文连续、避免旧记忆串台
- 为自建机器人复用本地记忆存储与检索能力
- 需要彻底遗忘指定记忆并防止复活的隐私场景

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让 AI 跨对话找回项目上下文与长期记忆** — 面向 DeepSeek Harness (DSH) 的本地优先记忆与上下文连续性套件。
> L21: - **标准 DSH 插件即插即用**：停用旧记忆插件即零代码切换，兼顾日常陪伴（时间锚定、防串人、自然回忆）与工程工作（多跳、精确标识、4h 折页、`>8 KiB` 工具按 KV-Cache 裁剪）。
> L22: - **作为一体化框架的记忆底座**（如 AuraBot V2）：通过 `dshMemoryWorker` / `dshAutoRecall` 或 stdio JSON-RPC 提供存储、检索、提纯、遗忘与压缩能力，上层保留各自的

## 星数曲线

```mermaid
xychart-beta
    title "kai-1730441704/Tidekeep 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `efa3badef33d` · [字段定义](../../DATASET.md)*

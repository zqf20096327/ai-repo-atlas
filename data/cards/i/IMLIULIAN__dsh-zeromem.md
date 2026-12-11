# IMLIULIAN/dsh-zeromem

⭐ 3 · JavaScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/IMLIULIAN/dsh-zeromem) · 个人维护 · 中文 README

**DeepSeek Harness 的本地记忆插件：证据绑定的 SQLite 记忆存取**

以单文件插件形式嵌入 DeepSeek Harness 的本地记忆引擎：基于 Node 内置 node:sqlite 与 FTS5（CJK 2-gram + 英文双轨索引）存取事实与证据片段，无需云向量库、Python 或原生编译。写入侧经分块、结构化抽取与准入检查流水线，默认用 Ollama 本地运行 Qwen3.5-4B-Memory-V2，也可切换 OpenAI 兼容云 API；每条事实硬绑定证据 ID，并支持时间过期降级、软删除与 SHA-256 校验恢复、只读 Markdown 导出与 WAL 在线备份。通过 pnpm 与 DSH 插件管理器或 CLI 安装，要求 Node >= 22.19。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- node:sqlite + FTS5 单文件引擎，零第三方运行时依赖、零原生编译
- 事实与原始证据片段硬绑定（evidence_ids），支持溯源验证
- 本地 Ollama 与 OpenAI 兼容 API 双后端可热切换，凭据本地存储并预脱敏
- 提供 5 个 DSH 工具、CLI、以及 Web/桌面管理面板

## 适用场景

- 让 DeepSeek Harness 长会话记住并检索历史事实
- 在完全离线环境下维护本地记忆库
- 将记忆以 Markdown 导出到 Obsidian 或做在线备份

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **ZeroMem (零忆) — Local, Evidence-Grounded Memory System for DeepSeek Harness (DSH)** · AGPL-3.0
> L13:  - Built directly on Node's built-in `node:sqlite` (`Node >= 22.19` / `Node 24`) with **dual-track CJK 2-gram + Eng
> L38:  - **5 Native DSH Tools** (strict lossless JSON): `zeromem_recall` (with `occurred_from` / `occurred_to` / `include

## 星数曲线

```mermaid
xychart-beta
    title "IMLIULIAN/dsh-zeromem 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `025998590450` · [字段定义](../../DATASET.md)*

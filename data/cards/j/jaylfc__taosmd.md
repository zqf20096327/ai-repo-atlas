# jaylfc/taosmd

⭐ 88 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/jaylfc/taosmd) · 个人维护

**本地离线运行的 AI agent 长期记忆系统：零损失归档+知识图谱检索**

Framework-agnostic 的本地记忆层，为各类 agent 提供持久记忆：所有内容先写入 append-only 归档（永不覆盖），检索数据从归档派生；每条抽取的事实经 verifier 与源文本核对，无法支撑的条目不进入召回。内置 ONNX 嵌入模型与 Ollama 运行的 Qwen3-4B 做事实抽取与回答，支持 RK3588 NPU 模型。提供 pip 包、MCP 服务器、setup.sh 一键脚本及 agent 自装提示词，多 agent 通过 agent 标签隔离。官方公布端到端 Judge 指标为 43-60%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零损失 append-only 归档，事实经 verifier 溯源校验
- 混合检索：向量+关键词，支持 MinLM/bge 嵌入与可选 rerank
- 本地运行：CPU 即可，NPU/GPU 可选，支持 Pi 4B 至工作站
- 提供 MCP 服务器与 agent 规则块，可多 agent 隔离共享

## 适用场景

- 给 Claude Code/Cursor 等 coding agent 接入持久记忆
- 离线或隔离环境下让 agent 记住用户偏好与历史
- 在树莓派/迷你主机等低配设备上运行 agent 记忆层
- 多 agent 共享一套记忆服务并按 agent 隔离

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Framework-agnostic AI memory system. Provable, auditable memory. 97.0% Recall@5 on LongMemEval-S.**
> L61: > **Install:** `pip install taosmd` (add the MCP server with `pip install "taosmd[mcp]"`). For a source install ins
> L17: - **On modest hardware.** Running an agent on a Pi 4B, a £170 Orange Pi 5 Plus, an Intel mini PC, an old laptop, or

## 星数曲线

```mermaid
xychart-beta
    title "jaylfc/taosmd 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-06", "2026-12-13", "2026-12-25"]
    y-axis "stars" 84 --> 89
    line [85, 86, 87, 88, 88]
```

2026-11-26 85 → 2026-12-25 88（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d43172128432` · [字段定义](../../DATASET.md)*

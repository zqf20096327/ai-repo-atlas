# topoteretes/cognee-rs

⭐ 76 · Rust · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/topoteretes/cognee-rs) · [官网](https://www.cognee.ai) · 组织维护

**Rust 版 AI 记忆引擎：将文本/文件/URL 变为可查询记忆**

以 Rust 实现的设备端 AI 记忆引擎，将原始文本、文件与 URL 摄取为持久的知识图谱并提供检索。核心是 remember/recall/improve/forget 四动词记忆 API，通过 cognee-cli 使用；recall 未指定查询类型时自动路由检索方式。默认特性集内嵌 SQLite、Ladybug 图存储与 LanceDB，无外部服务依赖；LLM 需 OpenAI 兼容 API key，可用 ONNX 或 Ollama 本地嵌入。库发布于 crates.io，并提供 JS/TS、Python（源码构建）、C FFI、Java 四种语言绑定，定位为 Python cognee SDK 的配套。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- remember/recall/improve/forget 四动词记忆 API 与会话级临时记忆
- 默认内嵌 SQLite + Ladybug + LanceDB，无外部服务依赖
- 提供 JS/TS、Python、C、Java 四种语言绑定
- 支持 ONNX/Ollama 本地嵌入与 Phi4 级设备端小模型

## 适用场景

- 为 AI Agent 添加持久化知识图谱记忆
- 设备端小模型场景下构建本地记忆存储
- 通过 CLI 记录并检索个人/团队知识条目

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **On-device AI memory in Rust.** Turn raw text, files, and URLs into a
> L9: to be a drop-in companion to the Python `cognee` SDK.
> L21: The four-verb **memory API** (`remember` / `recall` / `improve` / `forget`)
> L194: |**JavaScript/TypeScript** (Neon)|`npm install @cognee/cognee-ts` (npm)|ts/README.md|`import { Cognee } from '@cog

## 星数曲线

```mermaid
xychart-beta
    title "topoteretes/cognee-rs 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-19", "2026-11-26", "2026-11-29"]
    y-axis "stars" 68 --> 77
    line [69, 70, 71, 72, 73, 69, 73, 74, 75, 76, 76]
```

2026-10-27 69 → 2026-11-29 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `241e594ebc57` · [字段定义](../../DATASET.md)*

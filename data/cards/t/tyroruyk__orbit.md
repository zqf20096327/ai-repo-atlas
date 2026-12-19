# tyroruyk/orbit

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/tyroruyk/orbit) · [官网](https://ashenarc.com/labs) · 个人维护

**隐私优先的离线桌面 AI 工作区与 agent 工具箱**

基于 Tauri + Rust 的桌面应用，将本地文件工作区与 AI agent 结合：Chat 模式提供私有问答与文件夹 RAG，Code 模式提供带工具调用、diff 优先编辑和 Tree-Sitter 代码图的 agent harness。数据存于本机 WAL-mode SQLite，无账号、无遥测，默认经 Ollama 离线运行，也可接入 OpenAI 兼容 API。单回合最多 500 轮工具调用，含任务清单持久化、草稿恢复、SKILL.md 技能管理，支持 3B–4B 小模型读取大型 PDF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Ollama 自动检测，零配置离线运行，兼收 OpenAI/OpenRouter/vLLM 等兼容端点
- 混合 FTS5 + 嵌入检索与 doc_toc/doc_search 工具，使小模型可读大型文档
- Tree-Sitter 增量 AST 代码图（Rust/TS/Python/Java 等 8 种语言）
- diff 优先编辑、逐轮文件恢复与崩溃安全的草稿检查点

## 适用场景

- 在离线环境对本地代码库和文档进行私有问答
- 用本地模型运行带工具调用的编程 agent
- 在隐私要求高的场景下替代云端 AI 工具

## 场景标签

`编码 Agent` `RAG` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L4:  Your private, offline-first AI workspace &amp; agent harness.
> L45: 3. **Pick a mode** — **Chat** (private Q&A + folder RAG) or **Code** (autonomous agent harness with tools, diff-fir
> L19: > **Local-first by default.** Everything runs on your machine in a single WAL-mode SQLite database, with no account

## 星数曲线

```mermaid
xychart-beta
    title "tyroruyk/orbit 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `55ab15595a05` · [字段定义](../../DATASET.md)*

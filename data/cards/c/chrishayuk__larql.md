# chrishayuk/larql

⭐ 1,199 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/chrishayuk/larql) · [官网](https://vindex3.org) · 个人维护

**Rust 模型运行时：运行、服务、查询并编辑模型，观察内部状态**

以 Rust 编写的模型运行时，指向 Hugging Face 模型即可运行对话，通过 OpenAI 兼容 API 对外服务，并用查询语言 LQL 检查运行中的模型（top-k 预测、逐层贡献记录、注意力捕获）。核心是 VINDEX3 可执行且可检查的模型格式：模型首次下载时转换为该格式并缓存，支持以 .vlp 补丁对存储权重做非破坏性编辑、编译为 GGUF 导出，提供 Python 绑定与预编译二进制（macOS Metal / CPU 后端）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 服务（larql serve）
- LQL 查询语言：top-k 推断、逐层观察、交互式 repl
- 非破坏性权重编辑：.vlp 补丁可应用/移除/编译导出 GGUF
- 首次运行将 Hugging Face 模型转换为 VINDEX3 并缓存

## 适用场景

- 为应用或 agent 提供本地 OpenAI 兼容模型接口
- 检查模型内部逐层贡献与注意力行为
- 实验性地修改模型权重并导出到 llama.cpp/Ollama 可用格式
- 通过知识编辑实验修改模型已知内容

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: LARQL is a model runtime written in Rust. Point it at a Hugging Face model and
> L7: in a query language (LQL), record what happens inside it while it runs, and
> L8: experiment with edits — all from one file format, **VINDEX3**, that describes

## 星数曲线

```mermaid
xychart-beta
    title "chrishayuk/larql 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1173 --> 1203
    line [1175, 1179, 1185, 1193, 1195, 1196, 1198, 1199, 1200, 1201, 1198, 1199, 1200, 1199, 1199]
```

2026-11-15 1,175 → 2026-12-14 1,199（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `82ede5d4c32b` · [字段定义](../../DATASET.md)*

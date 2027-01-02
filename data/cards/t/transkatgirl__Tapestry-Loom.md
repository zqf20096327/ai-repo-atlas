# transkatgirl/Tapestry-Loom

⭐ 150 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/transkatgirl/Tapestry-Loom) · 个人维护

**面向高级用户的 LLM 基座模型文本生成界面**

一个面向 power user 的 LLM 基座模型（base model）界面应用，灵感来自 loom、mikupad 等同类项目，围绕文档节点树（weave）进行分支式文本生成与探索，支持自动节点扩展、seriation（配合嵌入模型）等功能。本身不做推理，通过 OpenAI 兼容接口对接外部推理引擎（推荐 llama.cpp 的 llama-server，vLLM 需附加请求参数），并说明各推理引擎与云供应商的兼容问题。应用处于开发中（work in progress），提供 Windows/macOS 二进制发布与 Rust 源码编译两条安装路径，许可证为 AGPLv3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 对接 OpenAI 兼容推理引擎/云供应商的基座模型分支生成界面
- 推荐 llama-server 并给出 vLLM 所需的额外请求参数
- 提供从其他 Loom 实现迁移 weaves 的 migration-assistant
- 基于 universal-weave 构建，可作参考应用；AGPLv3 许可

## 适用场景

- 本地通过 llama-server 等引擎对基座模型做分支式文本探索
- 从其他 Loom 类工具迁移 weaves 到本应用
- 作为参考实现学习如何基于 universal-weave 构建应用

## 场景标签

 · 领域:LLM 工具/文本生成前端

## 证据(README 行号)

> L3: A power user focused interface for LLM base models, inspired by the designs of loom, loomsidian, exoloom, logitloom,
> L99: llama.cpp's llama-server is recommended, as it has been confirmed to work properly with *all* of the features withi
> L109: **Ollama should *never* be used** due to bad sampling settings which cannot be overridden in API requests, along w

## 星数曲线

```mermaid
xychart-beta
    title "transkatgirl/Tapestry-Loom 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 91 --> 154
    line [96, 97, 98, 99, 149, 149]
```

2026-12-04 96 → 2027-01-02 149（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4d68d18ad8e5` · [字段定义](../../DATASET.md)*

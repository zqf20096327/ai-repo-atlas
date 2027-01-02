# Schero94/slipstream

⭐ 16 · Rust · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/Schero94/slipstream) · [官网](https://schero94.github.io/slipstream/) · 个人维护

**从 SSD 流式加载 MoE 模型的 macOS 本地推理应用**

Slipstream 是 llama.cpp 的分支，将 MoE 专家权重从 SSD 流式读入有界缓存（每层 CLOCK-LRU-K），使 16–36 GB 内存的 Apple Silicon Mac 能运行 35B–480B 编码模型。以自包含 `.dmg` 应用发布，引擎内置于应用中，无需编译或安装依赖；在本地 127.0.0.1:8080 提供 OpenAI 兼容 API，供 Kilo Code、Cline、Cursor、OpenCode 等编码助手接入；缓存不足时准入检查直接拒绝以避免系统崩溃。可选支持本地代码库索引（自建 embedding 服务器与 Qdrant 向量库）以及同网络多 Mac 协同（实验性）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- llama.cpp 分支，SSD 流式加载 MoE 专家权重（PGRN 层），低内存 Mac 可跑大模型
- 自包含 macOS 应用，内含引擎，拖入即用，提供 OpenAI 兼容 API（127.0.0.1:8080/v1）
- 一键配置 Kilo Code / OpenCode，改前备份编辑器配置文件
- 可选代码库索引：本地 embedding 服务器 + Qdrant 向量库

## 适用场景

- 在 16–36 GB 内存的 Mac 上本地运行超内存的 MoE 编码模型
- 为本地编码助手提供 OpenAI 兼容 API 后端
- 对大型代码库做本地索引以减少每次请求的提示长度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Slipstream is a fork of llama.cpp that streams Mixture-of-Experts (MoE) expert weights off your SSD instead of loadi
> L9: It ships as a Mac app with the engine bundled inside. Download the `.dmg`, drag it to Applications, open it. Nothing
> L116: 5. Click Start. Once the pill turns green you're serving an OpenAI-compatible API on `127.0.0.1:8080`.

## 星数曲线

```mermaid
xychart-beta
    title "Schero94/slipstream 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-22", "2027-01-02"]
    y-axis "stars" 10 --> 17
    line [11, 12, 13, 15, 16, 16]
```

2026-12-03 11 → 2027-01-02 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c9c9b09604f7` · [字段定义](../../DATASET.md)*

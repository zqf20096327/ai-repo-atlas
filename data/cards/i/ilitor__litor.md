# ilitor/litor

⭐ 12 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ilitor/litor) · 个人维护

**本地 CUDA LLM 推理引擎，附 Web UI 与 OpenAI/Anthropic 兼容 API**

以 RTX 3060 12 GB 为基准的本地 CUDA 推理引擎（litor-engine，源自 Strata）与 LITOR Studio Web UI 组成。支持 qwen4exp、qwen35、inkling2_loop、lfm2 等架构的自定义量化格式，提供 KV Q4/Q8 弹性上下文（最高 1M）、MTP 推测解码、CUDA Graphs、Turbo/lossless 模式切换。通过便携 zip 或源码构建（cmake）运行于 Windows，暴露 OpenAI 与 Anthropic 兼容端点、遥测与 Hugging Face 模型管理接口。文档给出各架构的 GPU 计算能力（sm_61 至 sm_120）构建说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic Messages 兼容 API（流式、tools、vision）
- 1M 上下文（KV Q4）与 MTP 推测解码、CUDA Graphs
- 内置 Hugging Face Model Hub 搜索、下载与磁盘删除
- SHA-256 delta 更新器与实时 GPU/RAM/tok/s 遥测

## 适用场景

- 在消费级 RTX GPU 上本地运行 GGUF 量化模型
- 为 Claude CLI / Desktop 等客户端提供本地 Anthropic 兼容后端
- 局域网内通过 --red 绑定 0.0.0.0 提供推理服务
- 管理本地 GGUF 模型库并热切换运行时配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Local CUDA inference engine (`litor-engine`, derived from Strata) + **LITOR Studio** web UI (`EN` / `ES` / `PT`).
> L41: ## Quick Start (Windows)
> L74: ## API Endpoints (`http://127.0.0.1:8095`)

## 星数曲线

```mermaid
xychart-beta
    title "ilitor/litor 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-14 12 → 2026-12-17 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `9ff1ed7d12a9` · [字段定义](../../DATASET.md)*

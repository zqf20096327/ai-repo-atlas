# enwove/flyx

⭐ 240 · C++ · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/enwove/flyx) · [官网](https://enwove.ai/product/flyx) · 组织维护 · 中文 README

**零依赖单文件本地 LLM 推理引擎，提供 OpenAI/Anthropic 兼容 API**

FLYX 是一个零依赖的本地 LLM 推理引擎，打包为约 58 MB 的 Windows 单文件可执行程序或 Linux tarball，直接运行 GGUF 模型并通过 OpenAI 与 Anthropic 兼容 API 提供服务。内置推测解码（MTP/DFlash2/DSpark/prompt lookup）、按 GPU 预调优的内核表、原生长上下文与自动显存/内存分配；自带 7 语言 Web 仪表盘用于模型管理、对话与遥测监控。仅要求 NVIDIA 驱动 ≥580，无需 CUDA Toolkit、Python 或 Docker；支持 Qwen3、Inkling-2-Mini、Llama 等指定架构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖单文件（约 58 MB），仅要求 NVIDIA 驱动 ≥580
- 内置推测解码（MTP、DFlash2、DSpark、prompt lookup）
- OpenAI 与 Anthropic 兼容 API，含工具调用与图像/PDF/Office 文档输入
- 内置 Web 仪表盘：模型管理、对话、吞吐与显存监控

## 适用场景

- 在消费级 NVIDIA GPU 上本地运行 GGUF 模型
- 为 Claude Code、Codex CLI 等编码 agent 提供本地 API 后端
- 通过浏览器仪表盘管理、下载模型并查看吞吐与显存占用
- 以 Docker 容器方式做固定端口部署（每卡一容器）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L22: **FLYX** is a zero-dependency local LLM engine that fits in a single ~58 MB Windows `.exe` — fast speculative decod
> L32: - **No install, no dependencies, ~58 MB** — CUDA and C++ runtimes are linked in; only the NVIDIA driver (≥ 580) is 
> L100: |OpenAI SDKs (Chat Completions, Responses, Completions)|`http://127.0.0.1:8080/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "enwove/flyx 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 0 --> 262
    line [17, 37, 56, 111, 131, 161, 204, 228, 235, 240]
```

2026-11-25 17 → 2026-12-05 240（+223）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9fe45e7963a3` · [字段定义](../../DATASET.md)*

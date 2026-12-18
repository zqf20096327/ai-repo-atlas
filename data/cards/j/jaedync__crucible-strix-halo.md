# jaedync/crucible-strix-halo

⭐ 114 · C++ · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 EXL3 LLM 推理引擎与 API 服务器**

面向 AMD Ryzen AI Max+ 395（gfx1151）单 GPU 架构的推理引擎，用 Rust 主程序加载 C++20 ROCm/HIP 的 EXL3 插件，将量化模型以 OpenAI 与 Anthropic 兼容 API 提供服务。支持精确投机解码（MTP/DFlash2）、分层内存/SSD KV 缓存、最多 16 路并发会话，附多模型网关仪表盘 Kiln。安装脚本写入 ~/crucible，源码构建需系统 ROCm 10.2；README 声明为面向单一 GPU 架构的研究软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI Chat/Responses 与 Anthropic Messages API，支持流式、tools、reasoning effort、vision 与 LoRA
- 精确投机解码（MTP 与 DFlash2），目标模型逐 token 验证
- 分层内存与 SSD KV 缓存，跨重启恢复多轮会话
- Kiln 多模型仪表盘与网关

## 适用场景

- 在 Strix Halo APU 上本地运行量化大模型并提供 API 服务
- 多模型切换与本地推理网关/仪表盘管理
- 长上下文多轮对话场景的 KV 缓存续接

## 场景标签

`推理引擎` `模型网关` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L3: A native C++/HIP and Rust EXL3 inference engine for AMD Strix Halo (`gfx1151`).
> L14: ## Install and serve
> L112: - OpenAI Chat, OpenAI Responses, and Anthropic Messages APIs with streaming, tools, reasoning effort, `--vision`, 

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 30 --> 95
    line [35, 38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90]
```

2026-11-19 35 → 2026-12-18 90（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `342ed0feac10` · [字段定义](../../DATASET.md)*

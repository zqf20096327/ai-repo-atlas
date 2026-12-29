# Ninnix/q36

⭐ 112 · C · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Ninnix/q36) · 个人维护

**面向 AMD BC-250 与 Apple Silicon 的本地 LLM 推理引擎**

QuarkStar 是一个自包含的本地推理引擎，专门运行 Qwen4-35B-A3B 等少数模型，不作为通用 GGUF 运行器。提供模型专属的 Vulkan 与 Metal 图执行路径，包含加载、提示渲染、工具调用、KV 状态、HTTP 服务器与内置编码代理（coding agent）。主要硬件目标是 $150 的 AMD BC-250（Linux/Vulkan）与 Apple Silicon M1+，支持 SSD 流式加载应对内存不足，并附带 GGUF/imatrix/质量/速度工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Vulkan（Linux/BC-250 优化快路径）与 Metal（Apple Silicon M1+）双原生后端，CPU 作为参考运行时
- 内置 q36-agent 编码代理（文件/搜索/shell/进程/网页工具）与 OpenAI 兼容 HTTP 服务器
- SSD 流式 engram 加载，33.6 GB 权重可在 16 GB 内存机器上运行
- 投机解码（--mtp）、视觉输入与方向转向（directional steering）支持

## 适用场景

- 在廉价 BC-250 机器上本地运行大模型并配合编码代理
- 在 Apple Silicon 上以 Metal 后端运行同一套 CLI/agent/服务器
- 为特定 GPU/模型/内存预算改造推理路径

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **QuarkStar** is a small native inference engine for **Qwen4-35B-A3B**.
> L9: Q36-specific loading, prompt rendering, tool calls, KV state, HTTP server,
> L47: * **AMD BC-250** (Cyan Skillfish, 24 CUs, 16 GB unified GDDR6) is the primary

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/q36 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 86 --> 114
    line [88, 89, 90, 92, 96, 97, 99, 100, 102, 104, 105, 106, 109, 110, 112, 112]
```

2026-11-30 88 → 2026-12-29 112（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `10f73edb6c27` · [字段定义](../../DATASET.md)*

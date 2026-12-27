# jaedync/crucible-strix-halo

⭐ 223 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎，提供 OpenAI/Anthropic 兼容 API**

针对 AMD Ryzen AI Max+ 395（gfx1151）单 GPU 架构的 C++/HIP 与 Rust 推理引擎。内置 8 个模型家族包（EXL3/MXFP4 格式），通过 Rust 服务端加载 C++ 插件进程内运行，对外提供 OpenAI Chat/Responses 与 Anthropic Messages API，支持视觉输入、最多 16 路并发流、精确投机解码与统一动态 GPU KV 池。提供预编译安装脚本，也可在系统 ROCm 10.2 下从源码构建。README 声明其为研究软件，默认仅监听 127.0.0.1 且无 TLS。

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

- 精确投机解码（MTP/DSpark/DFlash2），由目标模型验证
- 统一动态 GPU KV 池：前缀共享、暂停恢复、SSD 溢出
- OpenAI Chat/Responses 与 Anthropic Messages API，含视觉与 --lora
- Kiln 多模型网关与仪表盘

## 适用场景

- 在 Strix Halo APU 上本地运行多个开源大模型
- 为本地模型暴露 OpenAI/Anthropic 兼容接口供客户端调用
- 多路并发流式推理服务与 KV 缓存管理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Crucible is a native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`). Version `v0.59.0` adds Hy4.1-
> L76: - Rust `crucible` server loads C++20 ROCm/HIP EXL3 and native MXFP4 plugins (`libcrucible_*.so`) in-process.
> L79: - OpenAI Chat, OpenAI Responses (including Codex `namespace` tools), and Anthropic Messages APIs with vision, `--lo

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 26 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 32 --> 233
    line [48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150, 162, 174, 182, 199, 208, 217]
```

2026-11-28 48 → 2026-12-27 217（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2cd379416f06` · [字段定义](../../DATASET.md)*

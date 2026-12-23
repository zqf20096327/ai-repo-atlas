# jaedync/crucible-strix-halo

⭐ 174 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/jaedync/crucible-strix-halo) · 个人维护

**面向 AMD Strix Halo 的本地 LLM 推理引擎，提供 OpenAI/Anthropic 兼容 API**

针对 AMD Ryzen AI Max+ 395（gfx1151）单 GPU 架构的原生 C++/HIP 与 Rust 推理引擎：Rust 服务端进程内加载 EXL3 与 MXFP4 插件，服务 Mistral 5 Nano、Qwen4、Flash-Next、GLM-5.3、DeepSeek-V4.1 五个 MoE 模型家族，输出 OpenAI Chat/Responses 与 Anthropic Messages API。机制包括经目标模型验证的精确投机解码（MTP/DSpark）、带前缀共享与 SSD 卸载的统一动态 GPU KV 池、最多 16 流并发，附 Kilomulti 网关与仪表盘。要求 96–128 GB 统一内存与 ROCm 10.2，README 声明为面向单一 GPU 架构的研究软件。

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

- 支持 OpenAI Chat/Responses 与 Anthropic Messages API，含视觉与 --lora
- 精确投机解码（MTP、DSpark、DFlash2）由目标模型验证
- 统一动态 GPU KV 池：前缀共享、LIFO 暂停恢复、SSD 卸载
- 源码构建与预编译发布两种安装方式，后者内置私有 ROCm 运行时

## 适用场景

- 在 AMD Strix Halo APU 上本地部署并服务大型 MoE 模型
- 为本地模型提供 OpenAI/Anthropic 兼容接口供客户端调用
- 多客户端并发访问时的 KV 缓存与流式吞吐管理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A native C++/HIP and Rust inference engine for AMD Strix Halo (`gfx1151`), serving Mistral 5 Nano and four other MoE
> L76: - Rust `crucible` server loads C++20 ROCm/HIP EXL3 and native MXFP4 plugins (`libcrucible_*.so`) in-process.
> L79: - OpenAI Chat, OpenAI Responses (including Codex `namespace` tools), and Anthropic Messages APIs with vision, `--lo

## 星数曲线

```mermaid
xychart-beta
    title "jaedync/crucible-strix-halo 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 25 --> 187
    line [38, 41, 44, 47, 48, 49, 50, 51, 53, 56, 58, 60, 68, 72, 75, 77, 78, 80, 83, 86, 90, 114, 138, 150, 162, 174]
```

2026-11-24 38 → 2026-12-23 174（+136）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d2a2a63c5bb1` · [字段定义](../../DATASET.md)*

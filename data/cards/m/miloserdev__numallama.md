# miloserdev/numallama

⭐ 21 · C · MIT · 推送 2026-12-22 · [GitHub](https://github.com/miloserdev/numallama) · 个人维护 · 中文 README

**面向多路 NUMA Arm 服务器的 CPU 端 LLM 推理引擎**

numallama 是一个无外部依赖的 C 语言推理引擎（单翻译单元 runq.c），支持 Llama 3.x、Qwen2.5/Qwen3/Qwen3-MoE、Qwen3.5/3.8、GLM-5.3-Flash 与 Inkling-2-Mini 的 CPU 推理，针对 Ampere Altra/Neoverse N1 等 NUMA 架构调优，也提供 x86-64 与 ARMv8.0 可移植路径。提供 OpenAI 兼容服务器、CLI 聊天、Q8/Q4 量化、int8 KV cache、投机解码与模型导出脚本。要求 Linux、gcc/clang，模型文件需自备或从其 Hugging Face 仓库下载；自有格式不兼容 GGUF。项目源自 llama3.c/llama2.c 的 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多路 NUMA 权重/KV cache 切分，双路解码提升 50-85%
- Q8/Q4 量化、int8 KV cache 与量化嵌入表降低内存占用
- OpenAI 兼容服务器（SSE 流式、工具调用、continuous batching）
- 附带 Hugging Face safetensors 到自有格式的导出与量化工具链

## 适用场景

- 在多路 Arm 服务器上用纯 CPU 跑 Qwen/Llama 系列模型
- 通过 OpenAI 兼容接口把本地模型接入现有客户端
- 在没有 GPU 的板卡上用 portable 版本做推理
- 自行将 safetensors 权重转换为 Q4/Q8 量化格式

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: # numallama — fast NUMA-aware CPU inference for Llama 3.x, Qwen2.5, Qwen3 / Qwen3-MoE, Qwen3.5 / 3.8 and Inkling-2-M
> L51: - **OpenAI-compatible server (`-m server`)**: `/v1/chat/completions` with SSE streaming, tool
> L73: Requires Linux (pthreads, NUMA syscalls, futex) and gcc or clang; Python 3 with numpy is needed

## 星数曲线

```mermaid
xychart-beta
    title "miloserdev/numallama 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 15 --> 22
    line [16, 17, 18, 20, 21, 21]
```

2026-11-27 16 → 2026-12-26 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4dc1c50d7bd7` · [字段定义](../../DATASET.md)*

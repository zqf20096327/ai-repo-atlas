# rye-001/Qwenium

⭐ 10 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rye-001/Qwenium) · 个人维护

**MacBook 本地运行的 Qwen/Gemma/Muse LLM 推理引擎**

面向 Apple Silicon 的 C++ LLM 推理引擎，覆盖 Qwen、Gemma、Muse 三个模型系列，提供 OpenAI 兼容服务器、终端聊天和 C++ 库三种形态。关键机制包括推测性解码（suffix 复制与 DFlash2 起草模型）、对话落盘持久化与重启恢复、MoE 专家驻留 SSD 的显存扩展，以及注意力读取与输入消融等可核查输出接口。要求 Apple Silicon Mac 与 Xcode 命令行工具、CMake 从源码编译，模型以 GGUF 文件加载；长上下文支持上限 192K tokens。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器、终端聊天与 C++ 库三种使用形态
- 推测性解码：suffix 复制与 --draft-model 起草模型
- 对话落盘存储，重启后约 1 秒恢复；MoE 专家驻留 SSD 支持超内存模型
- 注意力读取与输入消融接口，提供 engine/readout API

## 适用场景

- 在 MacBook 上本地运行 Qwen Code 等编码 agent，无需云 API
- 为终端工具提供 OpenAI 兼容的本地推理接口
- 在 48 GB 内存上运行超过内存容量的 8-bit MoE 模型
- 需要核查模型回答依据（注意力/消融）的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Qwenium is an inference engine for Qwen, Gemma and Muse models on Apple Silicon.
> L7: OpenAI-compatible server, a terminal chat and a C++ library.
> L30: ./build/bin/qwenium-server -m model.gguf -c 8192 -s 2 --host 127.0.0.1     # or serve on port 8080

## 星数曲线

```mermaid
xychart-beta
    title "rye-001/Qwenium 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d90bf2874682` · [字段定义](../../DATASET.md)*

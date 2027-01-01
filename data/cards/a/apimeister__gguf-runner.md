# apimeister/gguf-runner

⭐ 18 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/apimeister/gguf-runner) · 组织维护

**纯 Rust 的 GGUF 模型运行库与 CLI，CPU 离线推理**

在 CPU 上以纯 Rust 运行 GGUF 模型的库和命令行工具，覆盖文本/工具调用、视觉、语音转写、说话人识别与人脸检测/嵌入。权重从文件或编译进二进制的字节做内存映射，推理依赖 CPU 向量指令（AArch64 NEON、x86 AVX2/AVX-VNNI/AVX-512 运行时选择），数据留在本机。支持 F32/Q4_0–Q8_0/Q2_K–Q6_K/IQ4_NL 等量化格式；CLI 提供 oneshot 与 REPL 两种模式及内置 agent 工具（文件读写、目录列举、白名单 shell 命令）。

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

- 纯 Rust 引擎，内存映射权重，离线运行且数据不出本机
- 内置 agent 工具循环：工具调用、结果回填、流式回调（REPL 默认启用）
- include_bytes! 将模型编译进单个可执行文件，fork() 多线程共享权重
- 语音转写、说话人验证/识别/diarization 与人脸检测嵌入在同一引擎

## 适用场景

- 在脚本/管道中一行命令调用本地 GGUF 模型生成摘要
- 为 Rust 程序嵌入文本/视觉/语音推理能力
- 会议录音转写并做说话人分段与身份识别
- 离线环境下用 REPL 对话并用内置工具操作项目文件

## 场景标签

`语音识别` `人脸识别` `推理引擎` · 领域:感知与多模态

## 证据(README 行号)

> L3: `gguf-runner` runs GGUF models on the CPU, in pure Rust. It is a library that puts text, vision,
> L6: Weights are memory-mapped from a file or from bytes compiled into the binary. Inference uses the
> L204: ## Command line

## 星数曲线

```mermaid
xychart-beta
    title "apimeister/gguf-runner 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-03 18 → 2027-01-01 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1b355126e39b` · [字段定义](../../DATASET.md)*

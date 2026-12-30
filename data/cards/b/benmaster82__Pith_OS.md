# benmaster82/Pith_OS

⭐ 15 · Assembly · MIT · 推送 2026-12-01 · [GitHub](https://github.com/benmaster82/Pith_OS) · 个人维护

**用 x86-64 汇编本地运行 LiquidAI LFM 模型的推理引擎**

以 NASM x86-64 汇编实现的 LiquidAI LFM3-1.7B（Q4_K_M GGUF）与 LFM2.5-350M（BF16）推理运行时，无 libc、无 Python。既可在 Linux 上以可执行文件运行，也可构建 ISO 从 BIOS/UEFI 裸机启动进入 Unicode 聊天控制台。实现 BPE 分词器、AVX2/FMA 计算核、最多 16 线程并行、块预填充与采样；LFM3 另提供 OpenAI 兼容 HTTP API（Linux 或裸机经以太网）。需 AVX2/FMA/F16C CPU，裸机需禁用 Secure Boot；请求逐个串行处理且无 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LFM3-1.7B 与 LFM2.5-350M 两个模型的汇编推理实现，输出经 Transformers FP32 参考验证
- 可从 BIOS/UEFI 裸机启动的独立内核 ISO（约 1.13 GB），启动后完全在内存中运行
- OpenAI 兼容 API：/v1/chat/completions 流式/非流式，官方 openai Python 客户端可直接连接
- 13 种键盘布局、CJK 与彩色 emoji 显示、/think 推理模式与采样参数命令

## 适用场景

- 无操作系统环境下从 U 盘启动直接与 LLM 对话
- 在 Linux 上以汇编运行时本地推理 LFM3-1.7B
- 通过 OpenAI 兼容 API 把裸机或 Linux 端模型接入现有客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  LiquidAI language models in x86-64 NASM, on Linux and as a standalone operating system.
> L30: Pithos CORE runs LiquidAI LFM3-1.7B, the main model, from its Q4_K_M GGUF, and LFM2.5-350M, the compact model, from
> L13:  OpenAI-compatible API, also on bare metal over Ethernet

## 星数曲线

```mermaid
xychart-beta
    title "benmaster82/Pith_OS 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-25", "2026-12-30"]
    y-axis "stars" 7 --> 16
    line [8, 9, 10, 11, 12, 13, 14, 15, 15]
```

2026-12-01 8 → 2026-12-30 15（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `cd0ede3c0d8d` · [字段定义](../../DATASET.md)*

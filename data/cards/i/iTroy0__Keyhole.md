# iTroy0/Keyhole

⭐ 22 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**在显存+内存+SSD 分层运行超大 MoE 模型的本地推理引擎**

用 Rust 从零编写的 MoE 模型推理引擎，面向超出单卡显存的模型：把专家按使用频率分配到 VRAM、锁定内存与 NVMe，GPU 与 CPU 并行计算各自持有的专家，配合自研起草头做投机解码与长读取批量计算。自带桌面应用，负责模型下载（SHA-256 校验）、启动引擎并在工作目录内执行任务；也可通过 keyhole-cli 以 OpenAI/Anthropic 兼容 API 提供服务。当前仅在一台参考 PC 上完成测量，Linux 为预览版，一次只处理一个请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家分层放置：VRAM 存高频专家，锁定 RAM 存其余，102 GB 模型可运行
- GPU 与 CPU 同时计算专家，专家不跨 PCIe 总线传输
- 起草头每 pass 平均保留 4.2 个 token，附长读取批量专家计算
- 自带应用可下载模型、启动引擎，并兼容 OpenAI/Anthropic 客户端

## 适用场景

- 在 16 GB 显卡上本地运行超出显存容量的 MoE 大模型
- 让模型在指定文件夹内读写文件并执行操作
- 通过本地 API 端点接入 Claude Code 或其他 LLM 客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: Keyhole is an inference engine, written from scratch in Rust, for mixture-of-experts models bigger than the GPU. On
> L125: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4 --> 23
    line [5, 6, 8, 10, 19, 20, 21, 22]
```

2026-12-10 5 → 2026-12-21 22（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4694614607d7` · [字段定义](../../DATASET.md)*

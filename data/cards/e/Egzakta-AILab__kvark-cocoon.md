# Egzakta-AILab/kvark-cocoon

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Egzakta-AILab/kvark-cocoon) · 组织维护

**面向 NVIDIA GPU 的确定性 Rust LLM 推理引擎**

一个约 19.7 MiB 的原生 Rust 推理二进制（Apache-2.0），内置 NVIDIA GPU kernel，通过四条规则（固定 prompt 分块、固定浮点加法顺序、一致的投机解码验证、按请求种子隔离随机性）在单一代际 GPU 架构内产生可复现的输出。支持单用户桌面卡到多用户批量服务（桌面卡最高 64 并发会话，H200 预览版最高 448）。Release 0.9.0 针对 RTX 3090/4090/RTX 6000 Ada 四种配置；提供 paged KV cache、/metrics、审计日志与离线重放校验工具（后者为实验预览）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 四条确定性规则保证同一 GPU 架构家族内输出可复现
- 单二进制约 19.7 MiB，18 个 workspace crate 均为 Apache-2.0
- 桌面卡 64 并发、H200 预览 448 并发的批量服务与 paged KV cache
- 附带 cocoon-rashomon 探针用于检测其他 OpenAI 兼容服务器的并发漂移

## 适用场景

- 需要 temperature=0 下跨并发规模得到稳定答案的评估与生产推理
- 在 RTX 3090/4090/RTX 6000 Ada 桌面与工作站卡上部署 LLM 服务
- 用独立探针审计现有 vLLM/SGLang/Ollama/llama.cpp 服务在并发下的答案漂移

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Kvark Cocoon is a ~19.7 MiB native Rust inference binary (Apache-2.0) with built-in NVIDIA GPU kernels designed to p
> L29: *All 18 workspace crates ship under Apache-2.0: single-user and multi-user batching (up to 64 concurrent sessions o

## 星数曲线

```mermaid
xychart-beta
    title "Egzakta-AILab/kvark-cocoon 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-30 7 → 2027-01-02 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a9f7f9a276e8` · [字段定义](../../DATASET.md)*

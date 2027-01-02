# parth-thakre/rdna4-lab

⭐ 64 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/parth-thakre/rdna4-lab) · 个人维护

**在 AMD RDNA4 显卡上本地运行 LLM 的容器化方案**

面向拥有 16 GB AMD Radeon RX 9070 XT、RX 9070 或 RX 9060 XT（实验性）的用户，提供在 Linux 上通过 ExLlamaV3 或 Radiance 引擎本地运行语言模型的下载镜像与安装指南。以 Docker/Podman 容器形式分发，支持 WSL2 下的 Windows 11；给出 Desktop 与 Full GPU 两种显存分配模式、CPU offload 配置，并附各模型在不同量化/上下文档位下的生成速度、prefill 与 KLD 指标表格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ExLlamaV3 与 Radiance 两种引擎及 Wave 3 补丁的预构建镜像
- Desktop 模式预留 2 GiB 显存、Full GPU 模式独占显存的分档配置
- 各模型的 tokens/s、prefill、KLD 与显存/内存要求对照表
- 附带 OpenCode 实际任务评测与基准测试工具

## 适用场景

- 在 RX 9070 XT 等消费级 AMD 显卡上部署本地 LLM
- 按显存和上下文需求挑选合适的量化与引擎组合
- 搭建本地编码 agent（Codex/Claude Code）的推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Run language models locally with ExLlamaV3 or Radiance on a 16 GB AMD Radeon RX 9070 XT, RX 9070 or RX 9060 XT.**
> L9: x86-64 Linux with Docker or Podman · Windows 11 with WSL2

## 星数曲线

```mermaid
xychart-beta
    title "parth-thakre/rdna4-lab 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 66
    line [37, 44, 54, 64, 64]
```

2026-12-28 37 → 2027-01-02 64（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1bd70ff18ff3` · [字段定义](../../DATASET.md)*

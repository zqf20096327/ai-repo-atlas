# parth-thakre/rdna4-lab

⭐ 64 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/parth-thakre/rdna4-lab) · 个人维护

**在 AMD RX 9070 XT 上本地运行 LLM 的容器化环境**

面向持有 AMD Radeon RX 9070/9070 XT（16 GB 显存）的 Linux 用户，提供用 ExLlamaV3 或 Radiance 运行本地语言模型的预构建容器镜像与安装指引。支持 x86-64 Linux 的 Docker/Podman 与 Windows 11 WSL2，提供 Desktop（预留 2 GiB 显存）与 Full GPU 两种显存分配模式，附模型性能表（KLD、tokens/s、上下文与槽位）、CPU offload 调优、基准测试工具、OpenCode 实测评估及编码 Agent（Codex/Claude Code）接入文档。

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

- 预构建容器镜像，支持 Docker 与 Podman
- Desktop 模式为其他应用保留 2 GiB 显存，Full GPU 模式独占
- 包含模型性能基准表与 250k prefill 测试工具
- 提供 OpenCode 真实任务评估与编码 Agent 配置文档

## 适用场景

- 在 RX 9070 XT 上本地推理大模型
- 对比不同量化配置在 RDNA4 上的生成速度与质量
- 为本地模型配置编码 Agent 工作流

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Run language models locally with ExLlamaV3 or Radiance on a 16 GB AMD Radeon RX 9070 XT.**
> L8: x86-64 Linux with Docker or Podman · Windows 11 with WSL2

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `976732830a71` · [字段定义](../../DATASET.md)*

# inferstep/ATLAS

⭐ 2,128 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/inferstep/ATLAS) · [官网](https://inferstep.com) · 组织维护 · 中文 README

**本地运行的开源编码 Agent：让小型模型在自有硬件完成软件工作**

ATLAS 是一个自托管的本地编码 Agent，围绕紧凑开源模型（GGUF）构建：atlas-tui 终端聊天客户端、atlas-proxy 代理循环（工具路由、GBNF 语法约束、安全限额）、V3 多阶段代码生成管线（PlanSearch、DivSampling、Budget Forcing、PR-CoT 修复、沙箱验证循环）、Geometric Lens 候选打分与沙箱构建验证。推理由本地 llama-server 完成，单张消费级 GPU 运行，无需托管 API 或第三方 API key。README 标注 3.1 线存在已知验证缺陷，基准数字已撤回。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- V3 多阶段管线：规划、多样化候选生成、预算分配与 PR-CoT 修复
- Geometric Lens 基于模型自身嵌入的候选打分，支持本地训练与在环重训
- 沙箱内编译、测试与修复，支持 Python/Rust/Go/C/Shell 等多语言
- GPU 加速量化推理覆盖 NVIDIA CUDA、AMD ROCm、Apple Metal 与 Vulkan

## 适用场景

- 在自有 GPU 上用小型开源模型处理真实代码编辑任务
- 生成的代码先在隔离沙箱编译测试后再接受
- 为其他 GGUF 模型训练 Lens 打分与 ASA 校准工件

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L26: **ATLAS is a local coding agent that brings frontier-style reasoning and verification to compact open models.** It 
> L63: 1. **atlas-tui** - native Bubbletea terminal UI; the canonical chat client. Type `atlas` in any project directory t
> L92: 6. **llama-server** - local LLM inference on one consumer GPU.

## 星数曲线

```mermaid
xychart-beta
    title "inferstep/ATLAS 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2106 --> 2130
    line [2112, 2113, 2111, 2109, 2108, 2111, 2110, 2116, 2118, 2119, 2120, 2121, 2122, 2123, 2124, 2125, 2127, 2128, 2128]
```

2026-11-29 2,112 → 2026-12-28 2,128（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a069490a89a7` · [字段定义](../../DATASET.md)*

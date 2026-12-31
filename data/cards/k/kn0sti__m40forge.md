# kn0sti/m40forge

⭐ 3 · C++ · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kn0sti/m40forge) · 个人维护

**在老款 Tesla M40 显卡上高速运行 MoE 本地大模型的 llama.cpp 分支**

面向持有 2015/2017 年老显卡的用户，提供针对 Tesla M40（Maxwell）与 GTX 1080 Ti（Pascal）手写 CUDA 内核的推理服务，支持 Qwen3.6/Qwen4 35B-A3B 两类 MoE 模型形状，Q4_0 量化、单请求、MTP 草稿令牌。在 llamaxwell-35 基础上增加双卡层切分、精确采样与 Qwen4 内核，附量化、校验、服务与基准脚本，以及 OpenAI 兼容 API 服务器和可选 Ollama 包装器。仅源码构建，无二进制与权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tesla M40 24GB + GTX 1080 Ti 双卡层切分，仅 8-32KB/token 跨 PCIe 链路
- Qwen3.6 类模型聊天采样达 106 tok/s（greedy 110）
- 一条构建覆盖两模型，附量化/校验/服务/基准脚本
- OpenAI 兼容 API（127.0.0.1:8080），可选 Ollama 包装器接入

## 适用场景

- 在 Tesla M40 24GB 上以可用速度运行 35B-A3B 级 MoE 模型
- 搭配 GTX 1080 Ti 组建低成本双卡本地推理
- 通过 OpenAI 兼容接口或 Ollama 接入本地聊天程序

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: # m40forge
> L5: **Fast local MoE LLMs on cards from 2015 and 2017.** m40forge runs Qwen3.6-35B-A3B-class models at **106 tok/s with 
> L117: **3. Serve** (OpenAI-compatible API on 127.0.0.1:8080, no web page, 32k context):

## 星数曲线

```mermaid
xychart-beta
    title "kn0sti/m40forge 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `248c1c3e3c1e` · [字段定义](../../DATASET.md)*

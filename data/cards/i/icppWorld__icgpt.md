# icppWorld/icgpt

⭐ 17 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/icppWorld/icgpt) · [官网](https://icgpt.onicai.com) · 组织维护

**在 Internet Computer 容器内运行 LLM 推理的链上提示词工作台**

ICGPT 是一个部署在 Internet Computer 上的 Prompt Studio：LLM 推理完全在 canister 内运行，模型权重存放于稳定内存，token 由容器内计算生成，不调用任何链下模型 API；提示词缓存也在容器内按用户隔离。后端基于 llama_cpp_canister（同一 wasm 部署 5 个模型容器，如 Qwen3-0.6B、Gemma-3-270M），配套 Motoko 编写的 icgpt_admin 管理容器实现管理员白名单与早期访问准入门槛。完整应用由 icgpt 与 llama_cpp_canister 两个仓库组成，通过 icp-cli 部署到本地或主网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 权重与推理全部在 canister 内完成，无链下 API 调用
- 同一 llama_cpp wasm 部署 5 个模型容器（Qwen2.5/Qwen3/Gemma-3/LFM2.5）
- icgpt_admin 容器提供管理员与早期访问白名单的硬性准入门槛
- 通过 icp-cli 的 icp.yaml 声明式管理容器、环境与控制器关系

## 适用场景

- 在 Internet Computer 上部署并运行链上 LLM 推理
- 针对与 funnAI mAIners 相同的链上模型调试和打磨提示词
- 本地搭建带前端、LLM 后端与身份容器的完整开发环境

## 场景标签

`提示工程` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Design, test & refine your prompts against a real LLM — running verifiably
> L13: The LLM runs entirely inside Internet Computer canisters — on-chain in the most
> L14: literal sense: **in-canister**. There is no API call to an off-chain model

## 星数曲线

```mermaid
xychart-beta
    title "icppWorld/icgpt 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-30 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f21394090a9b` · [字段定义](../../DATASET.md)*

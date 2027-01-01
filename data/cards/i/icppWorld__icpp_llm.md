# icppWorld/icpp_llm

⭐ 20 · C++ · MIT · 推送 2026-11-25 · [GitHub](https://github.com/icppWorld/icpp_llm) · [官网](https://icgpt.onicai.com) · 个人维护

**在 Internet Computer 链上运行 LLM 的项目**

提供在 Internet Computer（IC）的 canister 中运行 LLM 的方案与示例，包含 llama2_c 子项目的部署入门指南，并配套 ICGPT 在线演示。作者阐述链上运行的动机：本地 replica 开发部署、加密与区块链安全机制、与 tokenomics 的原生集成。附 QA 流程：MiniConda 环境、icpp-pro 依赖、wasi-sdk/dfx/clang++ 工具链、Makefile 测试与 GitHub Actions CI。指出 canister 存在内存与指令数限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供将 LLM 部署到 Internet Computer canister 的分步指南
- 配套 ICGPT 在线演示，曾运行本仓库模型
- MiniConda + icpp-pro 的 QA 测试流程与 CI 集成
- 子文件夹为独立的 icpp-pro 项目

## 适用场景

- 将小型语言模型部署到链上运行
- 研究链上生成式 AI dApp 的构建方式
- 在受限资源场景运行小型 LLM

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: # LLMs for the Internet Computer
> L13: A step-by-step guide to deploy your first LLM to the internet computer is provided in llama2_c/README.md.
> L30: Besides the ease of use and the enhanced security, running LLMs directly on-chain also facilitates a seamless integ

## 星数曲线

```mermaid
xychart-beta
    title "icppWorld/icpp_llm 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-12-03 19 → 2027-01-01 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `57675ba113b1` · [字段定义](../../DATASET.md)*

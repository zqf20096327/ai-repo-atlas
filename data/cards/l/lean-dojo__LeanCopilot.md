# lean-dojo/LeanCopilot

⭐ 1,362 · C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lean-dojo/LeanCopilot) · [官网](https://leandojo.org/leancopilot.html) · 组织维护

**在 Lean 定理证明器中原生使用 LLM 辅助证明**

以 Lean 4 库形式提供，将 LLM 接入 Lean 交互式定理证明环境：提供 suggest_tactics（生成策略建议）、search_proof（结合 aesop 搜索多策略证明）、select_premises（基于 LeanDojo 检索器选取前提）等 tactic，并支持在 Lean 内运行任意 LLM 推理以构建自定义证明自动化。内置 LeanDojo 模型可从 Hugging Face 下载，也支持本地（有无 GPU 均可）或云端的自带模型，通过 TextToText/TextToVec 接口与外部 Python API 服务器接入。要求 Lean ≥ v4.3.0-rc2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- suggest_tactics / search_proof / select_premises 三个内置证明辅助 tactic
- NativeGenerator 经 CTranslate2 与 FFI 在 Lean 内本地运行模型
- ExternalGenerator/ExternalEncoder 支持本地或远程自带模型（含 Python API server 示例）
- 模型可本地（无 GPU 亦可）或云端运行

## 适用场景

- 在 Lean 4 证明编写时获取策略建议与多步证明搜索
- 为形式化数学项目自动选取可用前提引理
- 在 Lean 环境内接入自定义 LLM 构建证明自动化或其它 LLM 应用

## 场景标签

`代码生成` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L5: Lean Copilot allows large language models (LLMs) to be used natively in Lean for proof automation, e.g., suggesting 
> L85: The tactic `search_proof` combines LLM-generated tactics with aesop to search for multi-tactic proofs. When a proof
> L97: You can also run the inference of any LLMs in Lean, which can be used to build customized proof automation or other

## 星数曲线

```mermaid
xychart-beta
    title "lean-dojo/LeanCopilot 星数(近 13 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30"]
    y-axis "stars" 1350 --> 1363
    line [1351, 1354, 1353, 1354, 1357, 1358, 1359, 1360, 1361, 1360, 1361, 1362, 1362]
```

2026-12-01 1,351 → 2026-12-30 1,362（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5b434c256c27` · [字段定义](../../DATASET.md)*

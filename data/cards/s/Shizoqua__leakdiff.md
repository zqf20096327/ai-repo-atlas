# Shizoqua/leakdiff

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Shizoqua/leakdiff) · [官网](https://shizoqua.github.io/leakdiff/) · 个人维护

**检索管线发布前隐私泄露回归检查工具：对比基线与候选运行并阻断未授权记录暴露**

以 Python 包与 CLI 形式提供的发布前检查工具：对同一组测试问题记录基线与候选两次检索运行，按标签逐问比对 retrieved 与 model_input 两个阶段，发现基线中不存在的新增未授权记录或证据丢失时以退出码 1 阻断合并；输入不可靠时返回 INCOMPLETE（退出码 2）。不调用模型、不评估答案、不做实时阻断。支持 GitHub Action 集成，提供 Haystack/LlamaIndex/LangChain/LightRAG 等框架的记录示例，比较在本地进行且无网络调用。状态为 alpha（0.4.1），单一维护者，文件格式在 1.0 前可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对检索与 model_input 两个阶段做基线/候选逐问比对，输出 PASS/BLOCK/INCOMPLETE 三种退出状态
- 六类 finding（new_forbidden、lost_evidence、missing_or_errored 等）区分阻断与不阻断
- 本地运行、无网络调用，报告只含 ID 与计数；demo 无需 API key
- 提供 Haystack、LlamaIndex、LangChain/LangGraph、LightRAG、Hermes Agent 的记录示例与 GitHub Action

## 适用场景

- 在 CI 中阻断把私有记录暴露给未授权角色的合并
- 修改检索参数（如 top_k）后回归检查泄露与证据丢失
- 接入 LangChain/LlamaIndex 等管线记录 model_input 做发布检查

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: **LeakDiff compares baseline and candidate retrieval runs and blocks a release if the candidate exposes private rec
> L44: - It does not call a model and does not grade answers.
> L96: The LeakDiff GitHub Action runs the compare step for you. It reports PASS, BLOCK or INCOMPLETE in the job summary, 

## 星数曲线

```mermaid
xychart-beta
    title "Shizoqua/leakdiff 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9d506cf5b92e` · [字段定义](../../DATASET.md)*

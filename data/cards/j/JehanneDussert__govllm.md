# JehanneDussert/govllm

⭐ 33 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/JehanneDussert/govllm) · [官网](https://arxiv.org/abs/2605.24737) · 个人维护

**部署 LLM judge 前，用人类真值检验其可靠性**

GovLLM 测试 LLM judge 与人类标注真值的一致性，输出按一致率排序的 judge 排行榜与每个 judge 的“身份卡”，标明其在透明度、数据隐私等准则上可依赖的范围。测试路径需 Python 3.11+ 与本地 Ollama，通过 pip 安装；另提供自托管平台（Docker），按 AI Act、GDPR 等准则画像持续为 LLM 回答打分并按用例路由模型，数据保留在本地基础设施。限制：语料 49 例、单标注者，指标非合规证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 49 条人工标注案例为真值评测 LLM judge 与人类判断的一致率
- 输出 judge 身份卡：标明可依赖与不可依赖的准则
- 自托管平台按 AI Act/GDPR/ANSSI/OWASP/RGAA 画像持续打分并路由模型
- 禁止自评：模型不评自己的回答

## 适用场景

- 上线 LLM judge 前验证其与人工判断的一致性
- 对 LLM 回答做持续合规评分并按用例选择模型
- 复现/对比本地小模型的 judge 表现

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: **GovLLM tests your LLM judge against human ground truth, before you rely on it.**
> L48: GovLLM is also a self-hosted platform. It scores your LLMs' answers continuously and routes each use case to the mo
> L23: You need Python 3.11+ and Ollama running locally.

## 星数曲线

```mermaid
xychart-beta
    title "JehanneDussert/govllm 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-18", "2026-12-28"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-29 31 → 2026-12-28 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `125815a19c8a` · [字段定义](../../DATASET.md)*

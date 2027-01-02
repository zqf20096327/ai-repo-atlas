# danielfullsite/memora-checks

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/danielfullsite/memora-checks) · [官网](https://memora.services/try?utm_source=github#pair) · 个人维护

**本地 RAG 检索回归检查工具：比对版本间答案来源 ID 变化**

以基线/候选 JSON 文件对比为核心机制，逐条比对已标注问题在两次检索运行中命中的来源文档 ID 与弃答情况，输出 recall、回归/改善计数与退出码，可接入 CI 作为发布门禁。提供 Python 与 Node.js 双 SDK 及 CLI，本地文件比对无需模型 API 与账号；只检查检索到的来源 ID，不评估生成答案的措辞与质量。另有 GitHub Action、Claude Code/Cursor 等客户端技能与公开基准（SciFact/NFCorpus）离线回放示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基线/候选 JSON 文件配对比对，输出逐条回归与退出码（0/1/2）
- Python 与 Node.js 双 SDK 及 CLI，本地运行无需模型 key 与账号
- 提供 GitHub Action 与 LangChain/LlamaIndex/Promptfoo/DeepEval 框架示例
- 包含 SciFact/NFCorpus 基准重排序回归的离线回放实验

## 适用场景

- 更换嵌入模型或分块策略后检查哪些问题丢掉了来源
- 在 CI 中把检索回归作为发布门禁
- 知识库文档更新后验证既有问答仍命中正确来源
- 复用 Promptfoo/DeepEval 已有的检索结果做配对检查

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # Memora Checks: find the questions your last RAG change broke
> L31: It checks which sources were retrieved, not the wording of the generated answer.
> L80: Already have retrieval evaluations? Keep them. Memora only compares the same reviewed cases across two knowledge ve

## 星数曲线

```mermaid
xychart-beta
    title "danielfullsite/memora-checks 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 4, 7, 7]
```

2026-12-24 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b5539ede7efe` · [字段定义](../../DATASET.md)*

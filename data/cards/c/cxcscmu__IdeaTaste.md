# cxcscmu/IdeaTaste

⭐ 37 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/cxcscmu/IdeaTaste) · [官网](https://cxcscmu.github.io/IdeaTaste) · 组织维护

**评估 LLM 研究品味：让 agent 提案并与 2026 实际论文对照**

被 ICLR 2027 接收的 benchmark：LLM agent 与人类研究者阅读同一份截至 2025 年的冻结文献语料后写研究提案，提案与 2026 年实际发表的论文在引用文献和陈述想法两方面做匹配比对，得到四个指标（citation/idea matching 与 diversity），并由人类专家盲评。安装用 pip editable 方式，数据约 530 MB 从 Hugging Face 下载；运行需填写模型 API key，评估通过 DeepSeek-V4-Pro 抽取 idea schema、GPT-5.6 Luna 逐槽判定，300 条提案约需 6,000 次 agent 调用，为付费 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四指标评估：引用匹配、想法匹配、引用多样性、想法多样性
- 四种 agent 引导方法：free/topic/landscape/frontier，frontier 两轮可检索首轮提案
- 任意 OpenAI 兼容端点无需改代码即可接入，模型经 models.yaml 配置
- 支持断点续跑：重复执行 generate 命令可恢复运行

## 适用场景

- 量化比较不同 LLM agent 生成研究想法与真实研究方向的吻合度
- 在自己的研究领域扩展 benchmark：新增社区、模型或引导方法
- 为科研 agent 研究提供带人类专家盲评的评估流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: IdeaTaste is a benchmark for research taste. LLM agents read a literature corpus frozen at 2025 and write research 
> L55: - **model**: the LLM behind the agent, one of `llama-4-scout`, `claude-haiku-4.5`, `gemini-3.5-flash-lite`, `deepse

## 星数曲线

```mermaid
xychart-beta
    title "cxcscmu/IdeaTaste 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-12-02 34 → 2026-12-31 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dfb7a348077d` · [字段定义](../../DATASET.md)*

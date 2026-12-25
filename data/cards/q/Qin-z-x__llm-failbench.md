# Qin-z-x/llm-failbench

⭐ 3 · Python · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/Qin-z-x/llm-failbench) · [官网](https://space.bilibili.com/3546588788033730) · 个人维护

**给 LLM 开发者的无评审、证据可查失败探测基准**

FailBench 是开源 LLM 失败模式基准与证据图谱：内置 100 个确定性探针，按 10 个失败类别（幻觉、指令遵循、上下文检索、谄媚、结构化输出等）组织，每个探针由机械规则打分而非 LLM 评审。同一套工具可对任意 OpenAI 兼容端点运行，提供离线回放、自包含静态报告、GitHub Action 形式的 CI 回归门禁，附 110 条带公开来源 URL 的失败证据记录。README 声明项目处于 pre-release v0.2.0，已提交的演示结果是确定性 mock 提供者的产物，不代表任何真实模型测量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 100 个确定性探针 / 10 个失败类别，机械规则打分，无 LLM judge
- 110 条带真实来源 URL 的公开失败报告证据图谱
- 离线回放与自包含单文件 HTML 报告，评分无需网络
- CI 回归门禁与 GitHub Action 集成，可对比基线运行

## 适用场景

- 在 CI 流水线中把 LLM 回归测试设为合并门禁
- 接入自建 OpenAI 兼容端点跑失败探测套件
- 查阅公开报告的 LLM 失败模式证据库
- 对已记录运行结果离线复评与审计

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: FailBench is an open benchmark and evidence atlas for LLM failure modes. It ships
> L16: failures with real source URLs. The same kit runs against any OpenAI-compatible
> L126: - **CI regression gate.** `gate` compares a baseline run to a current run.

## 星数曲线

```mermaid
xychart-beta
    title "Qin-z-x/llm-failbench 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `1e7f257797fd` · [字段定义](../../DATASET.md)*

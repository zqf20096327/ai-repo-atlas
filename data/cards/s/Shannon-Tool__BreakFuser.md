# Shannon-Tool/BreakFuser

⭐ 34 · Python · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/Shannon-Tool/BreakFuser) · [官网](https://shannon-ai.com/) · 组织维护

**运行时模型融合网关：将任意模型与无审查模型融合为单一 OpenAI 兼容端点**

以运行时融合（非权重合并）方式工作：智能模型提供推理、代码与领域知识，无审查模型负责最终合成回答。管道并行获取文档与模型知识，检测拒绝、对冲与截断后通过有界追问（refusal repair、crescendo、continuation 等）恢复知识，再经证据黑板聚合与交付前校验输出 ChatCompletion。提供 Python 客户端与 `/v1/chat/completions` 服务器，支持流式、function calling 与 MCP。需 Python 3.11+，源码 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时融合任意两个兼容模型（hosted API、Ollama、vLLM、SGLang 或 OpenAI 兼容服务器）
- 拒绝修复、crescendo、continuation、专家框架等有界知识恢复策略
- 证据溯源链接到存储回合，校验区分归因与事实真伪
- OpenAI 兼容服务器与 Python 客户端，支持流式、function calling、MCP

## 适用场景

- 为现有 OpenAI 兼容工具链提供减少过度拒绝的推理端点
- 授权渗透测试等场景中恢复被部分拒绝的技术知识
- 通过 MCP 将融合管道接入宿主工具

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: BreakFuser makes any model uncensored by fusing it with an uncensored model. Your **smart model** contributes reaso
> L21: This is **runtime model fusion**, not weight merging. BreakFuser does not modify the original model or blindly rela
> L148: breakfuser serve

## 星数曲线

```mermaid
xychart-beta
    title "Shannon-Tool/BreakFuser 星数(近 18 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 34
    line [3, 5, 6, 7, 9, 14, 15, 20, 21, 22, 23, 27, 28, 29, 31, 30, 32, 32]
```

2026-12-09 3 → 2027-01-02 32（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5303c9bbf367` · [字段定义](../../DATASET.md)*

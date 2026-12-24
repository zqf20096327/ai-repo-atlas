# lynote-ai/humanize-text

⭐ 3,431 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lynote-ai/humanize-text) · [官网](https://lynote.ai/ai-humanizer) · 组织维护 · 中文 README

**给需要改写 AI 生成文本的用户：LLM 重写+多引擎翻译的开源流水线**

开源的 AI 文本改写流水线：将 AI 生成的草稿经过两次 LLM 高温重写与两跳跨引擎机器翻译（中→日→芬→英），输出改写后的文本，并保留每一步的 trace（--verbose/--json）。提供 standard/advanced/focus 三档强度，focus 档含检测引导的反馈循环。运行方式包括 Python CLI、n8n 工作流和 Docker 部署的 REST 端点；LLM 后端默认 DeepSeek，也可配置其他 OpenAI 兼容端点。需要自备 LLM 与 Niutrans 的 API key。README 声明检测结果具概率性，不保证绕过检测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两步 LLM 重写+两跳多引擎翻译的 4 步流水线，全程步骤可追溯
- 三档处理强度：standard / advanced / focus（检测引导反馈循环）
- 三种运行方式：Python CLI、n8n 无代码工作流、Docker REST 服务
- 附开源的结构优先训练数据构建流水线（不含模型权重与完整数据集）

## 适用场景

- 把 AI 辅助写的英文草稿改写得更自然流畅
- 自托管一个文本改写 REST 端点供内部调用
- 用 n8n 把改写流程接入无代码自动化
- 研究 AI 文本的改写与训练数据构建方法

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Open-source AI humanizer: rewrite AI-generated drafts into natural, human-sounding prose — and see every step it t
> L56: The open pipeline combines two LLM rewrites with two machine-translation hops across distant languages and differen
> L51: - **Three ways to run it.** Python CLI, a no-code n8n workflow, or Docker.

## 星数曲线

```mermaid
xychart-beta
    title "lynote-ai/humanize-text 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3412 --> 3488
    line [3445, 3449, 3453, 3455, 3451, 3455, 3461, 3466, 3467, 3473, 3471, 3473, 3474, 3478, 3482, 3431, 3432, 3433, 3423, 3426, 3429, 3418, 3419, 3420, 3422, 3431]
```

2026-11-25 3,445 → 2026-12-24 3,431（-14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ff71dd274c8a` · [字段定义](../../DATASET.md)*

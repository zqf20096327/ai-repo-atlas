# ritenv/tokensift

⭐ 18 · TypeScript · MIT · 推送 2026-11-10 · [GitHub](https://github.com/ritenv/tokensift) · 个人维护

**面向 LLM 开发者的 prompt token 效率静态检查工具**

对 prompt 字符串、Message 数组与工具 schema 做确定性的本地 tokenizer 级静态分析：用服务商真实编码器分词（OpenAI 精确，Claude 用校准估算并标注 confidence），以 20 条规则找出 UUID、base64、重复块、未压缩 JSON 等浪费 token 的片段，并按当前价格换算成美元成本。以库、CLI（含 init/baseline/--fix/多种 CI 输出格式）和 vitest/jest matchers 三种形式使用；自述处于早期阶段。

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

- 基于服务商真实 BPE 编码器分词，OpenAI 精确计数，Claude 为校准估算并标注 confidence
- 20 条内置规则定位 UUID/重复块/pretty JSON 等 token 浪费并给出美元成本
- 提供 CLI、库与 vitest/jest matchers，支持 GitHub Actions/pre-commit/SARIF 输出
- dyn() 模板插槽区分静态成本与动态预算，检测破坏 prompt cache 前缀的动态内容

## 适用场景

- 在 CI 中检查 prompt 文件的 token 成本并在增长时报警
- 测试断言 prompt 不超过 token 预算且不出现 tokenift 错误
- 为 Edge/Serverless 环境做低体积 token 分析

## 场景标签

 · 领域:LLM 开发工具/静态分析

## 证据(README 行号)

> L10: Deterministic, local, tokenizer-level static analysis of prompt strings, `Message[]` arrays, and tool schemas.
> L22: If code linters are a useful comparison: this is that, but for token cost instead of style. Same idea as ESLint fla
> L24: Two ways to use it: as a library, called from your own code or test suite, or as a CLI, pointed at prompt files and

## 星数曲线

```mermaid
xychart-beta
    title "ritenv/tokensift 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [19, 18, 18]
```

2026-11-27 19 → 2026-12-26 18（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ae09baae054e` · [字段定义](../../DATASET.md)*

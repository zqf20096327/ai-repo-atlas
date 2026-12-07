# Lee-Dongwook/E2E-Self-Heal

⭐ 11 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Lee-Dongwook/E2E-Self-Heal) · [官网](https://pypi.org/project/ai-driven-e2e/#description) · 个人维护

**自动修复失效 Playwright E2E 选择器的 AI 代理引擎**

以 LangGraph 代理驱动的命令行/GitHub Action，用于修复因 UI 变更而失效的 Playwright E2E 测试。流程为诊断失败原因、生成补丁、在真实 DOM 上校验选择器唯一命中、重跑测试直至通过，并把修复写回或以补丁 PR 形式提交。提供 heal（改测试）与 review（仅输出源码级建议评论）两种模式；AST 锁限制只能改选择器/超时/等待方法，不改断言与测试逻辑。需要 Python 3.13+ 和仓库内的 Node Playwright 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Diagnoser→Patch Generator→Selector Verifier→Test Runner 的 LangGraph 修复循环
- 选择器在真实 DOM 校验唯一命中，0 或多匹配则回退重补
- AST 锁定改动范围，断言与测试逻辑不被触碰
- heal/review 双模式，review 模式以内联 PR 评论给出建议

## 适用场景

- UI 改版后批量修复失效的 E2E 测试选择器
- CI 中失败后自动开补丁 PR 供人工审查
- 以 review 模式分析选择器失效原因并建议更稳的定位方式

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L18: A **self-healing** engine that automatically repairs broken **Playwright** E2E tests with an
> L54: 3. **LangGraph agent** — `Diagnoser → Patch Generator → Selector Verifier → Test Runner`,
> L180: Works with **NVIDIA NIM (default), OpenAI, Anthropic (Claude), DeepSeek, OrcaRouter, or a local Ollama model** —

## 星数曲线

```mermaid
xychart-beta
    title "Lee-Dongwook/E2E-Self-Heal 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2026-12-07 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `86ece793a4e7` · [字段定义](../../DATASET.md)*

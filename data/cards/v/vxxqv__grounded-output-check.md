# vxxqv/grounded-output-check

⭐ 6 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/vxxqv/grounded-output-check) · [官网](https://github.com/vxxqv/grounded-output-check/releases/latest) · 个人维护

**核验 AI 回答引用是否来自其真实接收来源的离线 CLI 工具**

在提示词、模型或检索变更上线前检查 AI 回答中的引用：读取三份输入（来源文本、用例及其允许来源、带引文与字符区间的回答），逐条核验引文是否来自模型实际收到的来源文本，并比对精确字符区间。提供 audit（全量检查）与 compare（对两个运行做回归/修复对比）两个子命令，输出 JSON 报告与 fixture 指纹保证可复现，以退出码区分通过/失败/输入无效。离线运行，无运行时依赖。README 说明只做引文与来源溯源检查，不判断回答正确性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核验引文是否来自模型实际接收的来源文本，比对精确字符区间
- compare 子命令按用例 ID 报告回归与修复，含 fixture 指纹
- 离线运行，仅要求 Python 3.11+，无运行时依赖
- 退出码 0/1/2 区分通过、失败、输入无效，便于接入 CI

## 适用场景

- 在 CI 中拦截引用来源不存在或字符区间不匹配的 AI 回答
- 更换模型或检索配置后对比基线与候选输出的引用回归
- 对 RAG 回答做来源溯源层面的自动化回归测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Find broken citations in AI answers before a prompt, model, or retrieval change ships. The checker looks for sources
> L35: `audit` checks every case. `compare` checks the same fixtures against two runs and reports regressions and fixes by

## 星数曲线

```mermaid
xychart-beta
    title "vxxqv/grounded-output-check 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-02 4 → 2026-12-31 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `46caae828044` · [字段定义](../../DATASET.md)*

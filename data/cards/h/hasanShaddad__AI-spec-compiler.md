# hasanShaddad/AI-spec-compiler

⭐ 3 · C# · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/hasanShaddad/AI-spec-compiler) · 个人维护 · 中文 README

**为 AI 编码 agent 编译可校验规格的确定性编译器**

一个 spec-driven development 编译器：读取 BRD 与用户故事（EARS 模式规则、Given/When/Then 验收标准，支持英文与阿拉伯文），解析为类型化中间表示，用 Z3 SMT 求解器静态检查规则冲突、未覆盖用例、死端工作流、权限缺失等问题，输出供 AI 编码 agent 使用的 .aspec 紧凑规格与追踪文档。无 LLM 参与，相同输入产生相同输出。提供 Python 参考实现、.NET 10 实现与 NuGet 库，附带 spec-author 与 spec-consumer 两个 agent 技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Z3 SMT 求解器做规则冲突/缺口/死端等静态检查，并给出具体反例
- 英文与阿拉伯文（可混用）受控语言作为一等源语言
- Python 与 .NET 双实现输出相同文件；.NET 版提供 NuGet 库
- Merkle 树增量构建与稳定 prompt 前缀

## 适用场景

- 在交给编码 agent 前发现 BRD 中的矛盾规则与遗漏用例
- 用受控语言书写英文或阿拉伯文需求并生成 agent 可读规格
- 为 Claude Code 配置 spec-author/spec-consumer 技能辅助需求撰写与实现

## 场景标签

 · 领域:开发者工具/需求工程

## 证据(README 行号)

> L8: AI Spec Compiler is an open-source, deterministic compiler for **spec-driven development**. It turns a **business re
> L155: The output is plain text, so any agent that reads files can use it. Two agent skills ship in `skills/`:

## 星数曲线

```mermaid
xychart-beta
    title "hasanShaddad/AI-spec-compiler 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `359e0b59d319` · [字段定义](../../DATASET.md)*

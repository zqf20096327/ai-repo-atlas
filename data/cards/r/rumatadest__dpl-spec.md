# rumatadest/dpl-spec

⭐ 3 · MIT · 推送 2026-12-02 · [GitHub](https://github.com/rumatadest/dpl-spec) · 个人维护

**面向开发者：用类 BASIC 声明式语言编写 LLM 系统提示**

DPL 是一种通过系统提示编程大语言模型的结构化声明式语言规范，仓库主体为一份 v2.1 规范文本与 MIT 许可。其机制是利用大写关键字（NEVER/ALWAYS/IF/VERIFY/LOCKED/STOP 等）和固定块结构影响 token 概率，实现状态锁定、执行顺序与行为边界控制；核心块包括矛盾检测的 CONFLICT_RESOLVE、输出前结构化校验的 SELF_REVIEW_PASS、以及锚定澄清边界的 ASK 指令。模型不语法解析该语言。README 声明规范仍在实验阶段，开发已暂停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过大写关键字与固定块结构影响 LLM 行为，无需语法解析器
- CONFLICT_RESOLVE 块在执行前检测逻辑矛盾并阻止幻觉性变通
- SELF_REVIEW_PASS 强制输出前按 VERIFY 规则做结构化校验
- LOCKED 状态锁定防止模型在后续推理中静默更改结果

## 适用场景

- 为扩散模型编写多阶段、严格格式约束的文生图提示编译系统提示
- 维护有状态角色扮演与交互式小说中的角色一致性与行为约束
- 在网页聊天环境中约束工程助手的技术讨论与代码审查纪律

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: **DPL (Directive Prompt Language)** is a structured, BASIC-like declarative language for programming Large Language 
> L5: Unlike general-purpose programming languages, configuration formats (YAML, JSON), or markup, DPL is designed specifi
> L66: 3. Pass the DPL program as the system prompt to a reasoning-capable LLM (tested with Qwen, Gemma and GptOSS model f

## 星数曲线

```mermaid
xychart-beta
    title "rumatadest/dpl-spec 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `a4c97b944f5c` · [字段定义](../../DATASET.md)*

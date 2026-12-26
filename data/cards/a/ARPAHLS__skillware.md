# ARPAHLS/skillware

⭐ 204 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ARPAHLS/skillware) · [官网](http://skillware.site) · 组织维护

**为 LLM agent 提供模块化 Python 技能包的框架与注册表**

Skillware 是一个开源框架与技能注册表，将 agent 能力打包为自包含的 Skill（代码、契约、宿主指引、离线测试），并在加载时适配到不同宿主的工具格式，由应用自己运行 agent 循环。机制上强调预验证可执行代码、渐进式披露与提示缓存原语以缩减 Turn 1 提示 token，以及确定性执行与 AST 审计等安全设计。当前注册表含 14 类 35 个技能，需 Python 3.10+，从 PyPI 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Skill 五要素结构：Contract/Effect/Directive/Assurance/Interface
- 加载时适配到 Gemini、Claude、OpenAI、Ollama 等 OpenAI 兼容宿主
- JIT 渐进披露与提示缓存原语（ctx.tools/cache、prefix_fingerprint）
- 离线测试与 AST 审计，禁止运行时代码合成

## 适用场景

- 为 agent 应用安装即用的领域技能而无需自写工具 schema
- 在受监管的企业流程中执行确定性的预验证代码路径
- 多技能链式调用与分类目录浏览能力

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A Python framework for modular, self-contained skill management for machines.
> L24: **Skillware** is an open-source framework and registry for modular, actionable Agent capabilities. It installs know
> L54: Install the registry once. Skillware loads a bundle, adapts it to your host's tool format, and your app runs the ag

## 星数曲线

```mermaid
xychart-beta
    title "ARPAHLS/skillware 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 193 --> 205
    line [194, 195, 196, 198, 199, 200, 201, 203, 204, 203, 204, 204]
```

2026-11-27 194 → 2026-12-26 204（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d7563edb8f1e` · [字段定义](../../DATASET.md)*

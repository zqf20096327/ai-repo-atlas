# ARPAHLS/skillware

⭐ 196 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ARPAHLS/skillware) · [官网](http://skillware.site) · 组织维护

**为 AI agent 提供模块化技能打包与注册的 Python 框架**

Skillware 是一个开源框架与技能注册库，将 agent 能力封装为自包含的 Skill 包（契约、可执行 Python 效果、指令、离线测试与工具 schema），并通过加载器适配到不同宿主（Gemini、Claude、OpenAI、Ollama 及 OpenAI 兼容端点）。运行时采用渐进式披露（SkillContext 挂载一行式简介、分发时解锁完整 playbook）以减少 token 用量；安全机制包括隔离凭证提供者、AST 审计禁止运行时代码合成。面向企业工作流与 agent 开发者，要求 Python 3.10+。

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

- Skill 包含契约/效果/指令/保证/接口五部分，随附 card.json 元数据
- 加载器将技能适配到 Gemini、Claude、OpenAI、Ollama 等宿主的工具格式
- SkillContext 渐进式披露，按需解锁完整 playbook
- 每个技能有独立 pip extra，SkillLoader 校验 manifest 并提示缺失依赖

## 适用场景

- 为 agent 应用安装经过测试的领域技能而非临时生成工具代码
- 在多宿主（Gemini/Claude/Ollama）间复用同一套技能包
- 需要确定性执行路径的金融合规、遥测归一化等工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Skillware** is an open-source framework and registry for modular, actionable Agent capabilities. It installs know
> L30: Every new agent stack tends to reinvent tool schemas, system prompts, and safety rules. **Skillware** packages each
> L54: Install the registry once. Skillware loads a bundle, adapts it to your host's tool format, and your app runs the ag

## 星数曲线

```mermaid
xychart-beta
    title "ARPAHLS/skillware 星数(近 15 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 166 --> 198
    line [170, 168, 178, 180, 182, 183, 185, 190, 193, 192, 193, 194, 195, 196, 196]
```

2026-11-01 170 → 2026-12-04 196（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `939327ea553d` · [字段定义](../../DATASET.md)*

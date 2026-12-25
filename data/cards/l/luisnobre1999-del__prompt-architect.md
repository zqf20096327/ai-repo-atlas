# luisnobre1999-del/prompt-architect

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/luisnobre1999-del/prompt-architect) · 个人维护

**把口语化想法转成可验证编码 agent 提示词的 SKILL**

以 SKILL.md 开放标准发布、安装进 Claude Code 的技能：把口述、草稿等粗略想法整理为带目标、边界与完成标准的精简任务提示词，并输出建议的 agent、模型与推理档位；提供四种模式（单 agent、Orca 协调者提示词、worker Task Spec、CLAUDE.md/AGENTS.md/system prompt 上下文审计），缺信息时先提 1–4 个选择题再生成。附带无 LLM 的 prompt-lint hook 拦截误贴 API key。文档为巴西葡萄牙语，已声明仅在 Claude Code 与 Orca 上测试过。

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

- 四种模式：单 agent 提示词、Orca 协调者、6 字段 worker Task Spec、上下文审计
- 生成前按需提问（1–4 题），#direto 可跳过并列出声明的前提
- prompt-lint.py hook 无 LLM 运行，拦截误贴的 API key
- 支持 npx skills add 安装、git clone 手动安装，实验性兼容 Antigravity/Hermes/OpenCode

## 适用场景

- 把口述或深夜草稿整理成给编码 agent 的可执行任务提示词
- 在 Orca 里拆分多线任务生成协调者与 worker 规范
- 精简自己的 CLAUDE.md/AGENTS.md/system prompt

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L14: Skill (padrão aberto `SKILL.md`) que transforma ideias brutas, ditados de voz e rascunhos em prompts e especificaçõ
> L124: - **Testada no Claude Code e no Orca.** Em outros agentes o uso é experimental, e os caminhos de instalação acima 

## 星数曲线

```mermaid
xychart-beta
    title "luisnobre1999-del/prompt-architect 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b07c254e68c2` · [字段定义](../../DATASET.md)*

# lucifertrj/xqcstack

⭐ 40 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lucifertrj/xqcstack) · 个人维护

**给编码 Agent 加 xQc 风格提示词技能包（6 个技能）**

从 xQc 直播编码中提取的 6 个 Agent 技能插件包：swarm 将任务拆分给并行子代理、cook-mode 构建循环、narrate-it 游玩测试循环、good-cop-bad-cop 评审循环等。技能以口头触发词（如 "swarm it"、"let me cook"）激活，支持 Claude Code、Codex、Antigravity、Grok Build 插件安装，也可用 skills CLI 装入 Cursor、Copilot、Gemini CLI 等，或手动复制到各 Agent 的 skills 文件夹。附带 Python 校验脚本与基于真实调用的 evals 测试。作者声明为粉丝项目，与 xQc 无关联。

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

- 6 个技能：swarm 并行子代理、cook-mode、narrate-it、good-cop-bad-cop 等，各配口头触发词
- 支持 Claude Code / Codex / Antigravity / Grok Build 插件安装，及 skills CLI 装入其他 Agent
- 提供 Python 校验脚本与 evals 评测（触发判定 + 可选 LLM rubric 评分），免费检查离线运行
- 免安装方式：git clone 后手动复制技能文件到各 Agent 的 skills 目录

## 适用场景

- 在编码 Agent 中用 xQc 式提示词驱动多子代理并行开发
- 为 Claude Code / Codex 等插件生态贡献或试用技能包
- 用 evals 脚本验证技能触发与输出质量

## 场景标签

`多智能体` `编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Prompt like XQC.** Agent skills taken from xQc's vibe-coding streams, where he builds Roblox games by shouting at 
> L20: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "lucifertrj/xqcstack 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 16 --> 42
    line [18, 20, 29, 40]
```

2026-12-16 18 → 2026-12-19 40（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `33eec78b79be` · [字段定义](../../DATASET.md)*

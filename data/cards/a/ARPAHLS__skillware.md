# ARPAHLS/skillware

⭐ 199 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ARPAHLS/skillware) · [官网](http://skillware.site) · 组织维护

**为 LLM agent 提供模块化可执行技能包的 Python 框架**

Skillware 是一个开源框架与技能注册表，把 agent 能力打包为自包含的 Skill（含契约、可执行 Python、宿主指令、离线测试、工具 schema），并适配到 Gemini、Claude、OpenAI、Ollama 及 OpenAI 兼容宿主。运行时通过 JIT 渐进披露控制 token 消耗，加载器校验 manifest，每个技能有独立 pip extra。技能库按数据工程、合规、DeFi、金融、监控、安全等 14 类组织，共 30 余个注册技能。需要 Python 3.10+，各技能需按 extra 安装依赖并配置 API key。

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

- 技能打包为契约+可执行 Python+指令+离线测试的自包含 bundle
- 适配 Gemini/Claude/OpenAI/Ollama 等 OpenAI 兼容宿主的工具格式
- SkillContext JIT 渐进披露，按需挂载完整 playbooks
- 14 个类别、30 余个经策展与测试的注册技能

## 适用场景

- 为自建 agent 应用接入现成的领域技能（Gmail、合规、监控等）
- 在多个模型宿主间复用同一套技能定义
- 企业工作流中用预验证代码路径执行确定性操作

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Skillware** is an open-source framework and registry for modular, actionable Agent capabilities. It installs know
> L30: Every new agent stack tends to reinvent tool schemas, system prompts, and safety rules. **Skillware** packages each
> L54: Install the registry once. Skillware loads a bundle, adapts it to your host's tool format, and your app runs the ag

## 星数曲线

```mermaid
xychart-beta
    title "ARPAHLS/skillware 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 165 --> 202
    line [168, 178, 180, 182, 183, 185, 190, 193, 192, 193, 194, 195, 196, 198, 199, 199]
```

2026-11-07 168 → 2026-12-07 199（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `14245a06efd0` · [字段定义](../../DATASET.md)*

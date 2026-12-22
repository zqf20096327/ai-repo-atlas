# ARPAHLS/skillware

⭐ 204 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ARPAHLS/skillware) · [官网](http://skillware.site) · 组织维护

**给 LLM agent 安装可执行技能的 Python 框架与注册表**

Skillware 将 agent 能力打包为自包含的 Skill 捆绑包（合同、可执行 Python、指令、离线测试、工具 schema 五要素），一次安装注册表后由 SkillLoader 加载并适配到宿主 agent 的工具格式，应用自身运行 agent 循环。提供 CLI（list/paths/config/doctor）、每技能独立 pip extra、渐进式上下文披露（单行简介约 45 tokens，仅派发时解锁完整 playbook）。维护方为 ARPA Hellenic Logical Systems，注册表技能经人工策展与测试，要求 Python 3.10+。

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

- Skill 捆绑包含可执行 Python 与离线测试，运行时经宿主预编译执行而非模型现场生成代码
- 自适应 Gemini/Claude/OpenAI/Ollama 及 OpenAI 兼容宿主
- JIT 渐进披露与无状态前缀缓存原语以削减 Turn 1 提示 token
- CLI 验证、技能路径分层与配置文件支持

## 适用场景

- 为不同 LLM 宿主复用同一套经过测试的 agent 技能
- 企业合规、金融筛查等需要确定性输出的工作流
- 通过 pip extra 按需安装特定领域技能（如 Gmail 办公自动化）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: **Skillware** is an open-source framework and registry for modular, actionable Agent capabilities. It installs know
> L30: Every new agent stack tends to reinvent tool schemas, system prompts, and safety rules. **Skillware** packages each
> L54: Install the registry once. Skillware loads a bundle, adapts it to your host's tool format, and your app runs the ag

## 星数曲线

```mermaid
xychart-beta
    title "ARPAHLS/skillware 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 192 --> 205
    line [193, 194, 195, 196, 198, 199, 200, 201, 203, 204, 204]
```

2026-11-23 193 → 2026-12-22 204（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1dd90e3c5207` · [字段定义](../../DATASET.md)*

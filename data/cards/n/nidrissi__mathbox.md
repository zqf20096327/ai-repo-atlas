# nidrissi/mathbox

⭐ 24 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nidrissi/mathbox) · 个人维护

**面向数学研究者的 AI agent 技能与审稿工具集**

Mathbox 提供两个可独立安装的工具：一是为 Claude Code、Codex、Antigravity 提供的十一项 Agent Skills 插件，覆盖研究推进、证明审计、计算审计、文献核查、手稿审稿整合与数学校对；二是 Math Scout CLI（math-scout），通过 Anthropic/OpenAI API 对 LaTeX 手稿生成初审审稿报告，含五条审稿通道、回执组装与离线验证。技能各有证据标准与停止条件，并规定模型归属记录规则。本身不安装 SageMath、LaTeX 等项目依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十一项 Agent Skills 覆盖研究、验证、计算、文献、审稿与校对，每项有独立证据标准与停止条件
- Math Scout CLI 通过 Anthropic/OpenAI 生成 LaTeX 手稿初审报告
- 规划与离线验证无需凭据，remote 评审需配置凭据
- 模型归属（model attribution）分级记录规则与本地会话日志核验

## 适用场景

- 用 agent 技能推进猜想证明、构造反例等研究路线
- 对 LaTeX 手稿做初审审稿与修订复核
- 核查文献中定理的精确含义与新颖性声明

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Mathbox includes two independently installable tools for mathematical
> L6: - **Mathbox plugin** provides eleven Agent Skills for Claude Code, Codex, and
> L11: - **Math Scout CLI (`math-scout`)** reviews LaTeX manuscripts through Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "nidrissi/mathbox 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 20 --> 25
    line [21, 22, 24, 24]
```

2026-12-18 21 → 2027-01-02 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `400552528f92` · [字段定义](../../DATASET.md)*

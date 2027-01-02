# modelplan/modelplan

⭐ 79 · Swift · MIT · 推送 2027-01-01 · [GitHub](https://github.com/modelplan/modelplan) · [官网](https://modelplan.ai) · 组织维护 · 中文 README

**为 AI 编码订阅用户提供 Mac 配额监测与耗尽预测面板**

macOS 菜单栏/面板应用，聚合本机多个 AI 编码工具订阅的配额：按近期用量预测何时耗尽、显示官方公告的重置时间（标注 unconfirmed）、按天/模型/项目/会话统计 token 用量，并基于公开基准给每个模型标注 ★ 推荐力度与能力/成本/速度对比。数据由维护方自建公开数据集，每小时更新。要求 macOS 15+ 与 Apple silicon；另有免费网站 modelplan.ai、CLI 与 agent 技能。官方声明数据不出本机、无遥测，且只提建议不改变工具设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合多订阅配额并预测耗尽时间与重置节点
- token 用量按日/模型/项目/会话分维度统计
- 公开数据集提供模型能力、价格与重置规则对比
- 提供网站、CLI、agent 技能（npx skills add）三种使用形式

## 适用场景

- 在同一面板查看 Claude Code、Codex 等订阅剩余配额
- 提前知道本周配额会在何时用完
- 对比各模型在推荐力度下的能力与成本
- 让编码 agent 感知剩余配额以调整使用

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Track the quota of all your AI coding tools in one Mac panel. See when you'll run out, which effort to use, and when
> L130:  Which tools does it support?
> L132: Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot, ZCode (GLM), Kimi Code, Antigravity and more. Full list an

## 星数曲线

```mermaid
xychart-beta
    title "modelplan/modelplan 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 74
    line [41, 42, 45, 58, 66, 71, 71]
```

2026-12-04 41 → 2027-01-02 71（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2135fcf0ddad` · [字段定义](../../DATASET.md)*

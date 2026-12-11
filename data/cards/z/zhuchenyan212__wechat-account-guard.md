# zhuchenyan212/wechat-account-guard

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/zhuchenyan212/wechat-account-guard) · 个人维护 · 中文 README

**个微账号体检与封号自救的 AI 技能包**

以 SKILL.md 技能包形式安装到支持 Agent Skills 的 AI 客户端，按「先取证、再定级、后止损」的工作流输出风险分级（绿/黄/红，0–100 分启发式评分）、11 类封禁类型判断、申诉材料清单、7 天恢复 SOP 与事件复盘模板。以规则、模板和人工判断为主，明确不代申诉、不承诺解封、不指导规避平台风控。另附 27 个 wechat-* 运营技能系列仓库，并提供零依赖 MCP Server（Node 18+，9 个只读工具）供 Claude Desktop / Cursor / Cline 等客户端接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 绿/黄/红三级风险分级，20+ 因子启发式评分（账号年龄、同 IP 号数、加人节奏等）
- 11 类封禁/限制类型对照判断与对应止损动作
- 7 天恢复 SOP 与事件复盘模板、每周巡检台账 CSV
- 多渠道安装：skills.sh / SkillHub / ClawHub / Claude Code 插件市场 / MCP Server

## 适用场景

- 微信号被限制登录或封禁后，判断类型并整理申诉材料
- 私域团队、门店多号管理做账号风险体检与巡检台账
- 新号养号期间按评分因子控制加人节奏与环境配置

## 场景标签

 · 领域:社媒运营/风险合规工具

## 证据(README 行号)

> L8: > **一句话介绍（可直接引用）**：wechat-account-guard 是面向个人微信号 / 个微运营者的开源「账号体检 + 封号自救」Skill（AI 技能包），覆盖微信号封号、限制登录、辅助验证、解封申诉、新号加人受限、
> L10: 一个 Skill 文件包，装进你的 AI 客户端（Qoder、Claude Code、CodeBuddy、OpenClaw / ClawHub、SkillHub、skills.sh 等支持 Agent Skills 的客户端），它

## 星数曲线

```mermaid
xychart-beta
    title "zhuchenyan212/wechat-account-guard 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `944d60dd173d` · [字段定义](../../DATASET.md)*

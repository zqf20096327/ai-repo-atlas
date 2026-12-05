# cyberxiaowan/cyber-xiaowan

⭐ 418 · JavaScript · 推送 2026-12-03 · [GitHub](https://github.com/cyberxiaowan/cyber-xiaowan) · 个人维护 · 中文 README

**为 Personal Agent 安装的中文思考决策技能包**

一套以 SKILL.md 与 references/ 组织的 Agent 技能包，通过 npx 安装器写入 Claude Code、Codex、Cursor、Qoder 等宿主的 skill 目录，为用户的判断、写作、业务与生活决策提供思考框架。包含 12 条判断原则、Witness/Clarify/Audit/Architect/Act 五种协作姿态路由，及咨询诊断资料包生成；带实验性桌宠模式与升级备份机制。不含私有记忆，不自动发帖或读取消息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 npx 命令安装到多个宿主，自动检测本机可用 skill 目录并备份旧版
- 五种协作姿态按需路由，规则渐进式加载（SKILL.md + references/）
- 纯思考主脑：不自带读取私有消息或自动发帖脚本，安装器无上传/遥测代码
- 实验性桌宠模式随 Codex/DSH 会话事件实时切换六种状态

## 适用场景

- 用 Claude Code/Codex 等宿主时让 AI 帮我理顺混乱的想法并给出明确建议
- 写长文或自媒体内容时获得点评、改稿和结构梳理
- 预约咨询前自动整理链接、截图和数据成诊断资料包

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L19: > 面向 **Personal Agent（Grok Bot / Antigravity 等）** 以及 **Codex、Claude Code、Cursor、Qoder** 等环境。她不拥有小晚的私人记忆，也不会冒充小晚本人，但
> L80: 核心规则仍在 `SKILL.md` 与 `references/`：路由、判断方式和隐私边界不随宿主改变。
> L128: 详细规则采用渐进式加载：通用判断写在 `SKILL.md`，对话、商业判断、隐私和诊断资料整理分别放在 `references/` 中，只在相关场景读取。

## 星数曲线

```mermaid
xychart-beta
    title "cyberxiaowan/cyber-xiaowan 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 387 --> 420
    line [389, 406, 410, 414, 418]
```

2026-11-30 389 → 2026-12-05 418（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d5c831fa6feb` · [字段定义](../../DATASET.md)*

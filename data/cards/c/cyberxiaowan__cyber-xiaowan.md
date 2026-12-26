# cyberxiaowan/cyber-xiaowan

⭐ 429 · JavaScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/cyberxiaowan/cyber-xiaowan) · [官网](https://xiaowanbuzai.com/?utm_source=github&utm_medium=repo_sidebar) · 个人维护 · 中文 README

**给 Personal Agent 装的思考与决策外挂 Skill**

以 SKILL.md 加 references 形式分发的个人 Agent Skill 包：沉淀一套判断与思考方式，支持形成判断、内容写作改稿、澄清事实与感受、搭建问题结构、业务判断及诊断资料整理等协作姿态。安装器检测本机 Claude Code、Codex、Qoder、Cursor、Grok Build 等 skill 目录并写入，兼容文本 Bot 的 ZIP 导入；不含读取私有消息或自动发帖的脚本，隐私边界与渐进式加载规则写在其核心文件中。另提供零依赖的实验性桌宠模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx 一行安装，自动检测 7 类宿主的 skill 目录并备份旧版
- Witness/Clarify/Audit/Architect/Act 五种协作姿态按需路由
- 规则渐进式加载：通用判断在 SKILL.md，场景细则在 references/
- 实验性桌宠模式，零依赖本地运行，随 Codex/DSH 会话事件点亮

## 适用场景

- 脑子里的想法或业务问题理不顺时让 Agent 帮我梳理并给判断
- 写长文、公众号或内容改稿时获得点评与结构调整
- 准备咨询诊断前生成标准化的资料包

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22: > 面向 **Personal Agent（Grok Bot / Antigravity 等）** 以及 **Codex、Claude Code、Cursor、Qoder** 等环境。她不拥有小晚的私人记忆，也不会冒充小晚本人，但
> L65: > **小提示**：赛博小晚 3.0 是纯粹的**思考与决策主脑**（不自带读取私有消息或自动发帖的脚本）。把她装进你的 Agent，再配合你自己的飞书、日历、笔记或浏览器工具一起用，大脑和手脚就齐了。
> L131: 详细规则采用渐进式加载：通用判断写在 `SKILL.md`，对话、商业判断、隐私和诊断资料整理分别放在 `references/` 中，只在相关场景读取。

## 星数曲线

```mermaid
xychart-beta
    title "cyberxiaowan/cyber-xiaowan 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 385 --> 434
    line [389, 406, 410, 414, 418, 419, 421, 422, 423, 424, 425, 428, 427, 428, 429, 430, 429, 429]
```

2026-11-30 389 → 2026-12-26 429（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ec1cb56f465c` · [字段定义](../../DATASET.md)*

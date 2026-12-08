# cyberxiaowan/cyber-xiaowan

⭐ 422 · JavaScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/cyberxiaowan/cyber-xiaowan) · 个人维护 · 中文 README

**给 Personal Agent 装的思考决策技能包，帮助理顺写作与业务判断**

以 SKILL.md 与 references/ 文件组织的技能包，通过 npx 安装器部署到 Claude Code、Codex、Cursor、Qoder 等宿主的 skill 目录，或以 ZIP 导入 Grok Bot 等支持 Skill 的环境。内部按 Witness/Clarify/Audit/Architect/Act 五种协作姿态路由，通用判断规则与对话、商业判断、隐私、诊断资料整理规则分文件渐进式加载。不自带读写工具与脚本，依赖宿主 Agent 已有的搜索、日历等能力；不诊断心理疾病，不收集遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx 一行安装并自动检测本机可用宿主的 skill 目录，升级时自动备份旧版
- 五种协作姿态按需路由，规则分 SKILL.md 与 references/ 渐进式加载
- 实验性桌宠模式：六种状态动作，随 Codex/DSH 会话事件本地运行，零依赖
- 声明隐私边界：不读取私人记忆，安装器无上传与遥测代码

## 适用场景

- 脑子里想法很乱时让 Agent 帮我区分事实、解释与未知
- 做品牌、营销或内容业务中模糊决策时找搭档式判断
- 写长文或自媒体稿件时让 Agent 点评和改稿
- 预约咨询前让 Agent 帮我整理标准化诊断资料包

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L11: 我认为接下来就是 Personal Agent 的时代。我希望大家手里的 Agent 更轻一点、更聪明一点：你想做的各种事情、脑子里的需求，直接丢给它就好，让它作为另一个外挂大脑，帮你把各种东西梳理顺。
> L19: > 面向 **Personal Agent（Grok Bot / Antigravity 等）** 以及 **Codex、Claude Code、Cursor、Qoder** 等环境。她不拥有小晚的私人记忆，也不会冒充小晚本人，但
> L57: npx github:cyberxiaowan/cyber-xiaowan

## 星数曲线

```mermaid
xychart-beta
    title "cyberxiaowan/cyber-xiaowan 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 386 --> 424
    line [389, 406, 410, 414, 418, 419, 421, 421]
```

2026-11-30 389 → 2026-12-08 421（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c58aef0e299c` · [字段定义](../../DATASET.md)*

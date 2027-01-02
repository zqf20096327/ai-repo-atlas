# aiwithaltaz/shipright-audit

⭐ 14 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/aiwithaltaz/shipright-audit) · [官网](https://www.instagram.com/ai.with.altaz/) · 个人维护

**审计 AI 生成应用的可用性问题，产出可粘贴给编码工具的修复清单**

以 Claude Code 插件/技能形式分发的应用可用性审计工具：对其 URL 的每个界面进行遍历，检查 100 多项（任务可完成性、移动端适配、键盘可用性等），生成 report.html、fix-pack.md 与 ui-rules.md，修复文本可直接粘贴到 Claude Code、Cursor 等编码工具，并支持 --recheck 复检。登录通过浏览器窗口由用户自行输入，默认不发送、不发布、不支付；作者声明它不是安全测试，也不替代完整的无障碍审计与真实用户测试。AI 推理消耗用户自己的 Claude 计划或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 Claude Code 插件市场命令三步安装，另有面向 Cursor/Codex 的 clone 使用方式
- 输出 report.html、fix-pack.md、ui-rules.md 三类产物，修复按优先级与共享部件组织
- 支持 --recheck 复检修复效果、--deep 深度审计
- 作者给出 6 个真实应用的审计样本：143 项人工核验中 136 项成立

## 适用场景

- 用 AI 编码工具搭建应用后，逐一界面排查可用性问题
- 把审计产出的修复包粘贴给编码工具批量修改
- 迭代后用 --recheck 确认问题是否已修复

## 场景标签

 · 领域:软件开发/质量审计

## 证据(README 行号)

> L7: Open **Claude Code** and send these 3 messages, one at a time. Put your own link in the last one.
> L19: **Using Cursor, Codex or another AI coding tool?** Send this one message instead:
> L108: More than 100 things, in one list: can people finish the job, is the most important thing first, do buttons and me

## 星数曲线

```mermaid
xychart-beta
    title "aiwithaltaz/shipright-audit 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-31 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `162dcfaff64e` · [字段定义](../../DATASET.md)*

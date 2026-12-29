# Filtain/JobDevelop

⭐ 6 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Filtain/JobDevelop) · 个人维护 · 中文 README

**求职者的本地 AI Agent 技能：四平台扫描去重并直投**

一个遵循 Agent Skills 规范的求职技能包，面向找实习/工作的人群。它在本地运行有状态流水线：一次扫描 BOSS 直聘、实习僧、LinkedIn 与小红书四个渠道，用本地持久记忆（.runtime/ 与 SQLite）跨运行去重，将 JD 与简历项目证据编号比对，导出含

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次扫描 BOSS 直聘/实习僧/LinkedIn/小红书四平台并复用会话
- 本地持久记忆与 diff 引擎，跨运行去重，只呈现新岗位与临期岗位
- 简历拆为编号项目证据（E1/E2…）逐条审计 JD 匹配
- 本地 SQLite 反重复投递台账与 SMTP 一键直邮（需本地确认收件人）

## 适用场景

- 每周定时扫描四平台，只看新增与临期岗位
- 从小红书信息流中筛出创始人直招帖并一键投递
- 多助手共享同一工作区记忆，跨平台继续求职进度

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: 🔍 Scan 4 Platforms → 🧠 Deduplicate via Local Memory → 🎯 Audit JD Against Resume Evidence → 📊 Export "This Run's Dif
> L117: 🔒 **Local-first privacy**: Original resumes, profile memory, browser sessions, and mail receipts stay inside your 

## 星数曲线

```mermaid
xychart-beta
    title "Filtain/JobDevelop 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-22", "2026-12-26", "2026-12-29"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-04 4 → 2026-12-29 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `c937e54b53c9` · [字段定义](../../DATASET.md)*

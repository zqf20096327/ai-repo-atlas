# richig8-web/lyn0-academy

⭐ 18 · Python · MIT · 推送 2026-11-10 · [GitHub](https://github.com/richig8-web/lyn0-academy) · 个人维护

**每周一任务的教程包：教你搭建有身份与记忆的个人 AI agent**

按周组织的 mission pack 仓库，Mission 01 提供一组模板文件（SOUL_TEMPLATE.md 定义 agent 身份，USER_TEMPLATE.md 定义主人画像）与一个 Python 安装脚本 install.py：定位 Hermes home、自动备份旧文件、将模板安装为 SOUL.md 与 memories/USER.md，这两个文件每轮被注入 system prompt。前置要求是本机已运行 Hermes Agent，安装器仅需 Python 3.9+，无其他依赖、无网络调用。后续任务覆盖持久记忆、工具、文档、自动化等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- install.py 自动定位 Hermes home、带时间戳备份后安装模板
- SOUL.md 与 USER.md 每轮注入 system prompt
- 附 6 项 fresh-session 自检清单与 --check 空缺检查
- 纯 Python 标准库，无依赖、无网络调用

## 适用场景

- 让个人 AI agent 记住我的职业、工具与文件边界
- 为本机运行的 Hermes Agent 配置身份与主人画像
- 按周逐步给自己的 agent 加记忆与自动化能力

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: This repository holds the mission packs. One folder per week. Install it, run it, and your
> L20: |`mission.md`|The mission itself: why it matters, the mechanism, the 5 steps|
> L55: `SOUL.md` and `USER.md` are not documentation. They are injected into the system prompt on

## 星数曲线

```mermaid
xychart-beta
    title "richig8-web/lyn0-academy 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-26"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-27 17 → 2026-12-26 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8be33674785e` · [字段定义](../../DATASET.md)*

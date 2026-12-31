# abundantbeing/sauce

⭐ 9 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/abundantbeing/sauce) · [官网](https://abundantbeing.github.io/sauce/) · 个人维护

**为编码 agent 提供设计技能包，生成网站与应用**

Sauce 是一套面向编码 agent 的设计技能集：17 个技能与 15 种完整风格，以 SKILL.md 文件夹加无依赖脚本的形式分发，可在 Claude Code、Codex、Hermes 及任何读取 skills 的 agent 中使用。工作流包括读取客户真实信息、以种子化发牌机制分配风格/配色/hero/语气并避开近期构建记录、生成素材、构建页面，以及多宽度检查与 tells 扫描；Claude Code 插件版带有 Stop hook 的 finish gate。MIT 许可，通过 skills CLI、插件市场或 git clone 脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17 个技能与 15 种风格，纯 SKILL.md 与无依赖脚本，Agent Skills 兼容
- 种子化发牌脚本 deal.mjs 依据历史记录与用户好恶分配风格组合
- tells 检查扫描 320–1440px 多宽度、对比度、键盘与控制台
- Claude Code 插件 Stop hook 实现 finish gate，未达标不可停止

## 适用场景

- 让 Claude Code/Codex agent 按工作室流程生成风格化网站
- 对已有的 vibecoded 页面做减法重构
- 把统一风格延伸到应用与仪表盘界面

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L8:  Agent Skills compatible
> L10:  17 skills
> L21: Sauce is plain Agent Skills: folders of `SKILL.md` files, small dependency-free kits and scripts. It works in Claud

## 星数曲线

```mermaid
xychart-beta
    title "abundantbeing/sauce 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 10
    line [3, 6, 8, 9, 9]
```

2026-12-21 3 → 2026-12-31 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `02dcf364ca17` · [字段定义](../../DATASET.md)*

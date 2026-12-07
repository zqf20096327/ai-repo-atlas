# akseolabs-seo/cinematic-ui

⭐ 144 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/akseolabs-seo/cinematic-ui) · [官网](https://cinematicskill.com/) · 组织维护 · 中文 README

**让 AI agent 像导演一样设计并核查网站与 SaaS 界面的技能**

面向 Claude Code、Codex 等编码 agent 的 SKILL.md 技能包：用户提供一条产品专属设计规则与一个对比点，agent 按清单流程产出营销站或任务型 SaaS 界面，再用 Playwright 与 tells-check、app-screening 脚本核查渲染帧，检查 WCAG AA 对比度与 AI 套路模式。含 6 轴创意引擎、SaaS Workspace Engine、Blender 摄影棚布光与图像生成管线（Runware 后备），分 Quick/Standard/Flagship 三档深度。筛查与渲染脚本需项目内安装 playwright-core，视频渲染需 ffmpeg；未验证 Safari、Firefox、真机与读屏器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5-Axis SaaS Workspace Engine 与 6-Axis Creative Engine 的设计流程
- tells-check 与 app-screening 脚本核查渲染帧与 WCAG AA 文本对比度
- Blender 布光 rig 与 Codex 原生图像生成，Runware 作为后备路径
- 十个由 agent 生成的在线演示站点（cinematicskill.com）

## 适用场景

- 让 Claude Code 为产品生成营销首页并核查渲染效果
- 为后台/运营系统生成任务优先的 SaaS 界面
- 检查生成页面是否落入 AI 设计套路（bento 堆砌、假数据）

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: **v2.11.0** · An agent skill for distinctive marketing sites and task-first SaaS apps.
> L12: git clone https://github.com/akseolabs-seo/cinematic-ui ~/.claude/skills/cinematic-ui
> L108: **Any other agent:** point it at `SKILL.md`. Everything is plain Markdown, plain JavaScript and Node scripts, so

## 星数曲线

```mermaid
xychart-beta
    title "akseolabs-seo/cinematic-ui 星数(近 21 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 75 --> 150
    line [81, 101, 102, 103, 104, 103, 106, 110, 112, 113, 114, 116, 119, 120, 122, 134, 140, 142, 143, 144, 144]
```

2026-11-07 81 → 2026-12-07 144（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `11c8a6199a7c` · [字段定义](../../DATASET.md)*

# Kosmoray/opc-ai-os

⭐ 8 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Kosmoray/opc-ai-os) · [官网](https://dayanqianji.com/) · 个人维护 · 中文 README

**面向 AI agent 工作室的协议、布局校验工具与领域技能集合**

以 git clone 分发的资源集合：提供上下文长度约束协议（AE86-CONTEXT-GUARD）、三席位对抗式源码审计流程（100X-Trinity）、基于 Playwright 无头 Chromium 的页面布局校验脚本、两套 DESIGN.md 设计系统、16 个仅用 Python 标准库的 CLI 计算器，以及 180 个 SKILL.md 领域技能和 29 个多 agent 团队配置。技能兼容 Claude Code、Gemini CLI、Codex CLI、Cursor 等客户端。作者自述来自一个一人加七名 AI 总监的工作室，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 180 个无广告 SKILL.md 领域技能与 29 个多 agent 团队
- 16 个零第三方依赖的 Python 标准库 CLI 计算器，支持 --demo 与 --json
- Playwright 无头 Chromium 布局校验，覆盖 1440×900 与 1280×800 视口
- 32K 舒适区 / 80K 上限的上下文长度守卫协议与水印熔断阈值

## 适用场景

- 为 Claude Code / Cursor 等 agent 客户端加装领域技能
- 对幻灯片和滚动页面做确定性的布局与排版检查
- 按行业（液冷、半导体、电力、兽药等）做合同与报价的风险速查

## 场景标签

`多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L76: |Track|Count|Representative Skills (`skills/<slug>/SKILL.md`)|
> L83: Compatible out of the box with **Claude Code**, **Gemini CLI / Antigravity**, **OpenAI Codex CLI**, **Cursor**, **W
> L58: |`scripts/dayan_skill_finder.py`|Catalog CLI|Offline full-text search across all 180 bundled domain skills|

## 星数曲线

```mermaid
xychart-beta
    title "Kosmoray/opc-ai-os 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-10 8 → 2026-12-12 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `35e67d7fc5a9` · [字段定义](../../DATASET.md)*

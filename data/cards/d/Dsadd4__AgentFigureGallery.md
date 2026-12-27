# Dsadd4/AgentFigureGallery

⭐ 511 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Dsadd4/AgentFigureGallery) · [官网](https://dsadd4.github.io/AgentFigureGallery/) · 个人维护

**为编码 agent 提供科研绘图参考图库与自进化审美记忆**

面向 Claude Code、Codex、Cursor 等编码 agent 的科研绘图技能工具：内置 16,341 张以 Nature 系期刊为主的参考图，提供浏览器端图库浏览、视觉过滤与点赞/拒绝交互；通过在线学习更新来源、facet 与视觉签名权重，自动蒸馏 LIVING_STYLE_GUIDE.md 与反模式清单存于 ~/.agentfiguregallery/，并以 skill 形式安装给各编码 agent，使其绘图代码随用户偏好迭代。MIT 许可，Python 3.10+，提供一键安装脚本与手动安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16,341 张 Nature 风格参考图按图型分类，支持 facet 与视觉过滤
- 点赞/拒绝反馈驱动在线学习，生成并迭代 LIVING_STYLE_GUIDE.md
- install-skill 一键为检测到的多个编码 agent 安装 skill 包装器
- 个人偏好记忆存于 ~/.agentfiguregallery/，不随 git pull 覆盖

## 适用场景

- 让 Claude Code/Codex 等绘图时遵循我积累的审美偏好
- 在浏览器图库中筛选、标注科研图表参考
- 审阅生成的图表并回传 approve/rev verdict 使风格持续进化

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L13: **Self-evolving visual taste memory for scientific plotting agents.**
> L41: One command clones/updates AgentFigureGallery, creates `.venv`, and auto-installs the skill for every coding agent 
> L187: Maintained by **Yifan Li (Dsadd4)** · MIT License.

## 星数曲线

```mermaid
xychart-beta
    title "Dsadd4/AgentFigureGallery 星数(近 16 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 148 --> 544
    line [188, 189, 190, 189, 190, 181, 198, 207, 216, 227, 240, 254, 315, 401, 431, 511]
```

2026-11-28 188 → 2026-12-27 511（+323）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `280272abf3ec` · [字段定义](../../DATASET.md)*

# Dsadd4/AgentFigureGallery

⭐ 431 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Dsadd4/AgentFigureGallery) · [官网](https://dsadd4.github.io/AgentFigureGallery/) · 个人维护 · 中文 README

**为编程 agent 提供科研绘图参考库与个人视觉偏好记忆**

以 agent skill 形式为 Claude Code、Codex、Cursor 等编程 agent 提供科研绘图支持：内置 16,341 条主要来自 Nature 及其子刊的图表参考，通过浏览器画廊进行 Like/Reject 与原因标签标注，在线学习更新偏好权重，自动生成 ~/.agentfiguregallery/ 下的 LIVING_STYLE_GUIDE.md 供 agent 绘图前读取；被否决的风格会锁定为反模式。偏好记忆存储于 git 仓库之外，避免被 git pull 覆盖。完整 16k 参考池需另行通过 setup 命令从 Hugging Face 下载。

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

- 16,341 条 Nature 系期刊图表参考，按图型分类并支持视觉过滤
- Like/Reject 反馈驱动的在线偏好学习与 Gen N 演化循环
- 自动蒸馏 LIVING_STYLE_GUIDE.md 与强制反模式清单
- 一条命令为多个编程 agent 自动安装 skill 包装器

## 适用场景

- 让编程 agent 按我的审美偏好生成论文级图表
- 在浏览器画廊中浏览筛选 Nature 风格参考图
- 实验室共享统一的绘图风格配置

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: **Self-evolving visual taste memory for scientific plotting agents.**
> L14: AgentFigureGallery brings together **16,341 visual figure references** primarily from *Nature* and its sister journ
> L139: ├── LIVING_STYLE_GUIDE.md    # Auto-distilled Gen N rules read by coding agents before plotting

## 星数曲线

```mermaid
xychart-beta
    title "Dsadd4/AgentFigureGallery 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 156 --> 456
    line [188, 189, 190, 189, 190, 181, 198, 207, 216, 227, 240, 254, 315, 401, 431]
```

2026-11-27 188 → 2026-12-26 431（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ebf55fc2105e` · [字段定义](../../DATASET.md)*

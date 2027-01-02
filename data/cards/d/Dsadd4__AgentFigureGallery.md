# Dsadd4/AgentFigureGallery

⭐ 869 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Dsadd4/AgentFigureGallery) · [官网](https://dsadd4.github.io/AgentFigureGallery/) · 个人维护 · 中文 README

**为编程 agent 提供科研绘图参考库与自我演化的审美偏好记忆**

面向 Claude Code、Codex、Cursor 等编程 agent 的科研绘图技能资源：收录 16,341 张以 Nature 系期刊为主的图片参考及配套开源绘图代码，通过浏览器画廊让用户以 Like/Reject 加原因标签的方式反馈偏好，在线学习更新权重并自动蒸馏出 LIVING_STYLE_GUIDE.md；agent 绘图后用 inspect 检查图表、用 feedback 回传 verdict 关闭演化循环。个人偏好存于 ~/.agentfiguregallery/，跨仓库共享且不被 git pull 覆盖。MIT 许可，Python 3.10+。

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

- 16,341 张 Nature 系期刊风格图片参考，支持分面与视觉平衡过滤
- Like/Reject 反馈驱动的 4 层自演化循环，输出自动蒸馏的风格指南
- agentfiguregallery inspect 对渲染图做区域裁剪与质量检查
- install-skill 一条命令为检测到的多个编程 agent 安装技能包装器

## 适用场景

- 让 Claude Code/Codex 按我的审美偏好生成 Nature 风格出版级图表
- 在浏览器画廊里翻看参考图、点 Like/Reject 训练个人绘图品味
- 审稿返修前对图表做 zoom 检查直到 0 FIX / 0 WARN
- 实验室共享一套偏好档案（AFG_PROFILE_DIR）统一组内绘图风格

## 场景标签

`科研工具` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Self-evolving visual taste memory for scientific plotting agents.**
> L14: AgentFigureGallery brings together **16,341 visual figure references** primarily from *Nature* and its sister journ
> L58: - **Git-safe persistent memory**: Your personal evolution memory lives in `~/.agentfiguregallery/` (`preferences.js

## 星数曲线

```mermaid
xychart-beta
    title "Dsadd4/AgentFigureGallery 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 113 --> 937
    line [189, 190, 189, 190, 181, 198, 207, 216, 227, 240, 254, 315, 401, 431, 511, 621, 852, 869, 869]
```

2026-12-03 189 → 2027-01-02 869（+680）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `19f4f69a1571` · [字段定义](../../DATASET.md)*

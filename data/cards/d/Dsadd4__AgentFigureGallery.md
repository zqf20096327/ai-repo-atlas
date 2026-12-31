# Dsadd4/AgentFigureGallery

⭐ 852 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Dsadd4/AgentFigureGallery) · [官网](https://dsadd4.github.io/AgentFigureGallery/) · 个人维护 · 中文 README

**为编程 agent 提供科研绘图参考库与个人审美记忆**

以 agent skill 形式交付的科研绘图参考资源库：聚合 16,341 张以 Nature 系期刊为主的图像参考与开源绘图代码，供 Claude Code、Codex、Cursor 等编程 agent 在生成出版级图表前查询。通过浏览器画廊中的 Like/Reject 标签做在线学习，更新 ~/.agentfiguregallery/ 下的偏好权重与自动蒸馏的 LIVING_STYLE_GUIDE.md，绘图后可用 inspect 审图、用 feedback 回填 approve/revive 判定形成迭代闭环。MIT 许可，需 Python 3.10+，完整 16k 参考包需另行下载并支持国内镜像回退。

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

- 16,341 条 Nature 风格图像参考与开源绘图代码
- Like/Reject 反馈驱动的在线学习与 LIVING_STYLE_GUIDE.md 自动蒸馏
- agentfiguregallery inspect 对渲染图做分区检查（FIX/WARN 报告）
- 一条命令为 7 种检测到的编程 agent 自动安装 skill

## 适用场景

- 让编程 agent 生成的科研图表贴合我个人审美偏好
- 按图表类型浏览和筛选 Nature 风格参考图寻找版式灵感
- 实验室共享一套统一风格的绘图偏好配置

## 场景标签

`科研工具` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Self-evolving visual taste memory for scientific plotting agents.**
> L51: 1. Query & Visual Filter   ──▶  Facet + balanced visual filtering over 16,341 public references
> L14: AgentFigureGallery brings together **16,341 visual figure references** primarily from *Nature* and its sister journ

## 星数曲线

```mermaid
xychart-beta
    title "Dsadd4/AgentFigureGallery 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 114 --> 919
    line [188, 189, 190, 189, 190, 181, 198, 207, 216, 227, 240, 254, 315, 401, 431, 511, 621, 852]
```

2026-12-01 188 → 2026-12-31 852（+664）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a38c245d48e9` · [字段定义](../../DATASET.md)*

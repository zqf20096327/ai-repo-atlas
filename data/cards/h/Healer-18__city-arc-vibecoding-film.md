# Healer-18/city-arc-vibecoding-film

⭐ 9 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Healer-18/city-arc-vibecoding-film) · 个人维护 · 中文 README

**给 AI Agent 用的城市弧线宣传片制作流程 Skill**

将「城市弧线」城市宣传片制法封装为可复用的 AI Agent Skill：包含 39 刀硬切、圆弧构图（圆心 960,2660 / R=2200）、26 段真动态加 13 段静帧闪切、BGM 单帧卡点，以及红线校准与 motionDiff 的量化验收流程，分五阶段执行。成片规格 1920×1080、约 20 秒、604 帧@30fps。通过 git clone 后运行 Node 脚手架脚本新建城市项目，整个目录放入 Agent 的 skills 目录即可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个镜头主体顶点锁定同一圆弧的构图规范
- 红线校准叠加 + motionDiff 量化验收
- pack_01 模板排槽位，Node 脚本一键建新城市项目
- 五阶段流程含底图/动态/成片三道闸门

## 适用场景

- 给城市宣传片生成一套可复拍的工程化流程模板
- 换城市时套用模板槽位快速搭建新项目
- 把爆款宣传片拆解成可量化的剪辑规范

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L12: > 本仓库是按公开教程方法封装的 Skill，含完整参数规范与避坑经验，可直接放入 AI Agent 的 skills 目录使用。方法灵感来自薛猫的城市弧线动态大片教程，特此致谢。
> L47: 换城市时套 pack_01 换槽位，先出底图过闸门 1；刷到新爆款，拆解后扩 pack_02。把整个目录放入你的 AI Agent skills 目录即可触发使用。

## 星数曲线

```mermaid
xychart-beta
    title "Healer-18/city-arc-vibecoding-film 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-27 9 → 2026-12-31 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8ca3728e8494` · [字段定义](../../DATASET.md)*

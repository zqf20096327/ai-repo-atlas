# aibox22/readmeX

⭐ 665 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/aibox22/readmeX) · 个人维护 · 中文 README

**Agent Skill：让 AI 代理读仓库后撰写、审查并优化 README**

readmex 是一个部署在 Agent Skills 宿主（如 Cursor）中的技能，而非独立 CLI。三步工作流：为无 README 的项目起草；对照仓库内容核查命令与声明并输出评分卡；优化静态 SVG 工作流图等视觉资产。安装方式是将 skill 目录复制到宿主的 skills 目录，随后在对话中以 /readmex 提示词调用。审查流程先返回评分卡并等待确认再修改文本；图像生成与 GIF 制作需显式批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三步工作流：创建、对照仓库审查（评分卡）、视觉优化
- Python 脚本扫描仓库并做机械核查，评分卡基于证据
- 静态 SVG 工作流图由 Node.js 入口渲染，无需 npm install
- GIF 制作可选，依赖 Pillow、ffmpeg 与 rsvg-convert/sips

## 适用场景

- 为缺少 README 的项目快速起草说明文档
- 对现有 README 做对照仓库的审查与修正排序
- 为 README 生成架构图与工作流示意图

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L30: readmex is an Agent Skill for writing, reviewing, and improving READMEs. It asks the agent to read your repository 
> L103: readmex runs inside an Agent Skills host rather than as a standalone README generator. The host agent follows the 

## 星数曲线

```mermaid
xychart-beta
    title "aibox22/readmeX 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04"]
    y-axis "stars" 646 --> 674
    line [660, 659, 648, 664, 671, 672, 666, 664, 665, 665]
```

2026-11-01 660 → 2026-12-04 665（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d644f12f7b1f` · [字段定义](../../DATASET.md)*

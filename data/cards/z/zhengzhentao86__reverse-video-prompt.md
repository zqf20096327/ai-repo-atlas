# zhengzhentao86/reverse-video-prompt

⭐ 80 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/zhengzhentao86/reverse-video-prompt) · 个人维护 · 中文 README

**短视频反推提示词的 Codex 技能：从参考片还原镜头**

以 Codex skill 形式发布的提示词工程规则集：分析有权的参考视频或连续帧，识别产品类别、卖点、镜头意图、前 3 秒钩子与平台本地化信号，输出可直接用于 AI 视频模型的提示词；生成失败后可对比原片与生成片做差异诊断并迭代新版提示词。支持把可复用经验沉淀进 SKILL.md 规则，经 GitHub CLI 显式授权后可向作者仓库提交案例，或写入用户自己的 Feishu/Lark Base。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从参考视频、连续帧或分镜反推生成提示词
- 原片 vs 生成片差异诊断与提示词迭代
- 失败经验可沉淀为可复用 skill 规则，支持 GitHub issue/PR 社区迭代
- 显式授权后可同步到 GitHub issue 或用户自有 Feishu/Lark Base

## 适用场景

- 为抖音/快手/TikTok 等平台短视频复刻反推提示词
- TikTok Shop、抖音电商等电商视频的爆款复刻
- AI 视频生成失败后对照原片诊断并修正提示词

## 场景标签

`提示工程` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L56: 把仓库克隆到 Codex skills 目录：
> L76: 安装后在 Codex 里直接说：
> L222: - `SKILL.md`: 触发说明和主工作流

## 星数曲线

```mermaid
xychart-beta
    title "zhengzhentao86/reverse-video-prompt 星数(近 11 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 67 --> 81
    line [68, 69, 71, 72, 73, 74, 75, 76, 79, 80, 80]
```

2026-12-12 68 → 2027-01-01 80（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `11c2c27a6f96` · [字段定义](../../DATASET.md)*

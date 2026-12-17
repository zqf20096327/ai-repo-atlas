# marswjf/agent-year-film

⭐ 3 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/marswjf/agent-year-film) · 个人维护 · 中文 README

**为 AI 编码工具用户生成年度回顾短片的 Agent Skill**

以 Agent Skill（SKILL.md）形式分发：读取 Claude Code、Codex、Cursor、Kiro、Antigravity、Trae 等本机会话记录，经采集清洗、摘要生成、采访分镜、配乐节拍对齐、Canvas 逐帧渲染与 ffmpeg 编码五个阶段，输出横版 1920×1080 与竖版 1080×1920 视频。摘要可经 OpenAI 兼容外部 API 或子代理生成；完整流程仅在 Windows 11 上验证，会话采集只用 Python 标准库。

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

- 读取六种 AI 编码工具的本机会话并清洗为时间线
- 配乐节拍分析，镜头与动效对齐到拍点
- 导出横版与竖版 30 fps 视频，分段并行渲染
- 采集过程只读且不联网，发送前遮盖密钥并需确认

## 适用场景

- 年终回顾一年使用 AI 编码工具的工作历程
- 为个人项目整理时间线并生成纪念短片
- 替换三个内容文件复用渲染管线制作其他主题短片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: agent-year-film 是一个 Agent 技能（Skill），用于读取本机 AI 编码工具的会话记录，生成年度回顾短片。
> L13: 许多音乐和支付类应用会在年底提供年度回顾，而经常使用 AI 编码工具的人，一年的工作过程分散在各个工具的会话记录中。这些记录大多保存在本机，本项目将其读取并整理为时间线，最终生成一支带配乐的年度回顾短片。
> L17: - 读取 Claude Code、Codex、Cursor、Kiro、Antigravity 和 Trae 的本机会话，去除工具调用、命令输出和思考过程。各工具可读取的范围见采集会话。

## 星数曲线

```mermaid
xychart-beta
    title "marswjf/agent-year-film 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `53c134da16f4` · [字段定义](../../DATASET.md)*

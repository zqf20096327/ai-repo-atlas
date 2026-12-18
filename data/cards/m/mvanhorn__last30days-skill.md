# mvanhorn/last30days-skill

⭐ 85,331 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/mvanhorn/last30days-skill) · 个人维护

**AI agent 技能：跨 20+ 社交平台搜索近30天热点并合成简报**

以 Agent Skills 规范（SKILL.md）分发的社交搜索技能：并行检索 Reddit、X、YouTube、TikTok、HN、Polymarket 等来源，按点赞、浏览、赔率等互动数据打分，由 agent judge 合成一份近30天简报。零配置即可用 Reddit/HN/Polymarket/GitHub，其余来源通过 setup wizard 配置 API key 或浏览器会话解锁；部分来源依赖本地 PATH 上的配套 CLI 工具。通过 Claude Code 插件市场或 npx 安装到 50+ 兼容宿主。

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

- 并行检索 20+ 来源并按真实用户互动数据打分
- 零配置：Reddit、HN、Polymarket、GitHub 即刻可用
- 支持 50+ Agent Skills 宿主（Claude Code、Codex、Cursor 等）
- 发现模式：输出按增速排序的 5-10 个新兴话题

## 适用场景

- 重要会议前查某人/某公司最近30天的动态
- 公司发布产品前了解其招聘与专利信号
- 调研某话题在 AI 圈的新兴讨论热点

## 场景标签

 · 领域:AI 基础设施/Agent 工具

## 证据(README 行号)

> L21: This README tracks the current v4 pipeline. The runtime skill spec lives in skills/last30days/SKILL.md, which is th
> L29: **Codex, Cursor, Copilot, Gemini CLI, or any of 50+ Agent Skills hosts:**
> L31: npx skills add mvanhorn/last30days-skill -g

## 星数曲线

```mermaid
xychart-beta
    title "mvanhorn/last30days-skill 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 72258 --> 86519
    line [73446, 75051, 75698, 76325, 76790, 77399, 78332, 79271, 80058, 80654, 81037, 81416, 81989, 82898, 83320, 83630, 83920, 84190, 84609, 84860, 85331]
```

2026-11-25 73,446 → 2026-12-18 85,331（+11,885）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `615c5177b14f` · [字段定义](../../DATASET.md)*

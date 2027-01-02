# Dani-Devlop/edit-master-skill

⭐ 8 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Dani-Devlop/edit-master-skill) · 个人维护

**让任意 AI agent 执行短视频剪辑流程的 SKILL.md 技能包**

以一个 markdown 技能文件加组件库的形式分发，载入 Claude Code、Codex、Cursor、Gemini CLI 或普通聊天后，指导 agent 跑完整剪辑管线：转录切分、场景规划、图文场景、卡拉OK字幕、调色、3D点缀、音效、多平台成片输出。含 19 种场景类型、钩子公式、五阶段工作流与二元可见质量检查加独立盲评机制。渲染在 agent 的沙箱/云端完成，本地无需高配硬件，最终交付 MP4。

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

- 19 种图文场景类型与卡拉OK字幕（词级时间戳同步、RTL/波斯语支持）
- 质量门：10 项二元可见检查 + 独立盲评 ≥70% IG 风格匹配 + 帧裁剪证明
- 全自动化：歌曲识别（指纹+歌词）、素材源抓取、风格提案
- 多平台母版输出：Reels/Shorts/TikTok/Telegram/LinkedIn 及 1:1、4:5 版本

## 适用场景

- 把原始素材交给 agent 剪成 30 秒 IG 风格短视频
- 为 Reels/Shorts/TikTok 批量生成多平台成片与封面
- 在无文件系统的聊天界面粘贴 SKILL.md 直接使用剪辑模式

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: **One markdown skill + a component library that turns ANY AI agent into a
> L53: No filesystem? Paste SKILL.md at the top of any chat — it runs as a mode.
> L57: - **Claude Code / Codex / Cursor / Gemini CLI:** copy SKILL.md (+ components/,

## 星数曲线

```mermaid
xychart-beta
    title "Dani-Devlop/edit-master-skill 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 8
    line [3, 4, 6, 7, 7]
```

2026-12-07 3 → 2027-01-02 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `eb12112dd2a1` · [字段定义](../../DATASET.md)*

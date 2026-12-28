# DJAndy0102/ONYX-DiscFrame

⭐ 17 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/DJAndy0102/ONYX-DiscFrame) · 个人维护 · 中文 README

**给 AI agent 的离线影片导演与制作技能框架**

以 SKILL.md 技能形式安装到 agent skills 目录的影片制作框架：agent 解读创作简报后，本框架负责分镜规划、镜头校验、连贯性检查、时间预览与成片装配。采用 L0-L3 分级工作流，从纯 Python 离线分镜板到外接 ComfyUI/Blender/云端视频 API 生成素材后统一质检交付。运行需 Python 3.10+ 与 FFmpeg，不含模型权重、付费云 API 实现或自动艺术评分；V1.0.1 的 ComfyUI 真机渲染验收尚未通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 形式安装进 agent skills 目录，由宿主 agent 解释简报并产出素材
- L0-L3 分级：纯 Python 离线分镜板 → FFmpeg 动态分镜 → 本地装配 → 宿主产出交付
- V1 提供零 MCP 本地后端探测（GPU/ComfyUI 127.0.0.1:8188/Blender）与防幻灯片动态门控
- doctor.py 预检 FFmpeg、硬件编码器、GPU 档位、磁盘空间与 30s 时长预算

## 适用场景

- 让 AI agent 按自然语言简报规划并执行广告/短片分镜
- 本地 ComfyUI 或 Blender 渲染流程的镜头调度与连贯性把关
- 云端视频 API 生成片段前的预算控制与成片后的质检装配

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L12: Install the folder with SKILL.md in your agent's skills directory. Give
> L113: ONYX DiscFrame V1 acts as a **production controller, continuity guard, pixel motion gate, and automated post-produ
> L62: |L0|Python alone|Shot checks, offline board, benchmark and score sheets|

## 星数曲线

```mermaid
xychart-beta
    title "DJAndy0102/ONYX-DiscFrame 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 7 --> 18
    line [8, 17]
```

2026-12-27 8 → 2026-12-28 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `027f75735e0e` · [字段定义](../../DATASET.md)*

# DJAndy0102/ONYX-DiscFrame

⭐ 18 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DJAndy0102/ONYX-DiscFrame) · 组织维护 · 中文 README

**给 AI agent 的离线电影导演制作技能：分镜、连续性、QC、成片**

以 SKILL.md 形式安装到兼容 agent（如 Claude Code、Codex）的电影导演与制作框架，把创意简报转化为结构化分镜计划，维护镜头连续性，执行动态画面 QC，并装配已批准镜头。提供场景决策卡、六种蒙太奇方法决策指引，L0-L3 分级离线能力（Python→FFmpeg→素材→外部渲染）。自带几何预演板与演示脚本，无 pip 安装、API key 或网络即可运行；真实视频生成依赖用户自备的 ComfyUI/Blender 或云端工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种蒙太奇方法与场景决策卡的结构化导演工作流
- L0-L3 离线分级：Python+FFmpeg 即可输出几何预演 MP4 与字幕
- 本地 ComfyUI 回环自动化与 Blender 渲染适配器（需另行安装）
- 预检 doctor 脚本：FFmpeg、硬件编码器、GPU、磁盘空间核查

## 适用场景

- 用已有视频生成工具按分镜计划制作短片
- 多镜头项目中的角色/资产连续性追踪与部分重拍
- 无模型权重与付费 API 的离线预演与镜头板检查
- AI 表演镜头与 3D/图形镜头的混合装配交付

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: An open-source, offline-first AI film directing and production skill. Turn a creative brief into a deliberate shot p
> L19: DiscFrame gives a compatible AI agent a structured directing workflow, rather than replacing its video generation e
> L57: Download onyx-discframe-v1.0.2.zip, extract it, and place the entire `onyx-discframe/` folder in your compatible ag

## 星数曲线

```mermaid
xychart-beta
    title "DJAndy0102/ONYX-DiscFrame 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7 --> 19
    line [8, 17, 18, 18]
```

2026-12-27 8 → 2026-12-31 18（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `58e927fff4ca` · [字段定义](../../DATASET.md)*

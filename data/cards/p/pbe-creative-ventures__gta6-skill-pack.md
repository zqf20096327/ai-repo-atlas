# pbe-creative-ventures/gta6-skill-pack

⭐ 3 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/pbe-creative-ventures/gta6-skill-pack) · [官网](https://pbecreativeventures.com/gta6-pack/) · 组织维护

**给 AI Agent 用的 GTA 6 剪辑技能包：把自有直播 VOD 做成 Shorts/长视频**

面向能在本机执行命令的 AI Agent 的技能包：输入用户自有或获授权的直播 VOD，产出竖版 Shorts、两个 16:9 长视频（故事视频与高光集锦），附带逐词字幕、手机风格封面、18 种预设视觉样式与 8 个可商用音效，以及标题、描述、话题标签等发布包装。工作流要求用户逐步审看并与 Agent 共同调整，未经用户确认不发布。运行需 Python 3 与 ffmpeg 6+，首次转录下载约 500 MB 语音模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐词字幕与手机风格封面生成
- 18 种可选视觉样式（6 种 PBE 样式 + 12 种团队样式）
- 8 个免版税音效（含可商用场景）
- 占位符检查脚本 tools/placeholder_check.py 与自动化校验（同步、响度、闪光、首帧）

## 适用场景

- 把自己的直播录像剪成 YouTube Shorts/TikTok/Reels
- 为频道批量生成带品牌元素的封面与发布文案
- 让 Agent 生成故事视频与高光集锦两种长视频

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Take a stream you own, or have permission to use. Your Agent edits it into finished, branded Shorts plus two long-fo
> L99:  01 Your Agent asks how you want to start: quick, or a few questions first. Then it takes a VOD you own, or have pe

## 星数曲线

```mermaid
xychart-beta
    title "pbe-creative-ventures/gta6-skill-pack 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `4b6f810e74bf` · [字段定义](../../DATASET.md)*

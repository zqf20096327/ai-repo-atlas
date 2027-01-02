# soyenriquerocha/editor-pro-max

⭐ 332 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/editor-pro-max) · [官网](https://www.tododeia.com) · 个人维护

**用自然语言驱动 Claude Code 生成与剪辑视频的 Remotion 工具集**

将 Claude Code 转为视频编辑器的模板项目：用户以自然语言描述需求，Claude 基于内置的 25 个 React 组件与 10 个平台模板编写 Remotion 组合并渲染为 MP4。编辑已有素材时走五段流水线（元数据提取、音频提取、Whisper.cpp 词级转录、静音检测、背景移除）。全程本地运行，无需 API key；依赖 Node.js 20+ 与 Claude Code CLI，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个 Remotion 组件与 10 个平台尺寸模板（TikTok/YouTube/Instagram 等）
- Whisper.cpp 本地转录生成词级字幕，FFmpeg 做静音检测与音频提取
- 7 个 AI skills 与 5 个流水线脚本，由 Claude 调用完成分析到渲染
- 无 GUI、无导出配置、无 API key，全本地运行

## 适用场景

- 用一句话生成 TikTok/YouTube 宣传视频
- 给口播视频自动加词级字幕并剪掉静音
- 为 Instagram 抽取 30 秒短片
- 做多幻灯片演示视频或产品发布公告视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: Editor Pro Max turns Claude Code into a professional video editor. Instead of dragging clips on a timeline, you des
> L131: |Claude Code|AI agent that writes and edits compositions|

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/editor-pro-max 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-26", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 323 --> 333
    line [324, 325, 326, 327, 328, 330, 332, 332]
```

2026-12-12 324 → 2027-01-02 332（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `a986c4b6f9a8` · [字段定义](../../DATASET.md)*

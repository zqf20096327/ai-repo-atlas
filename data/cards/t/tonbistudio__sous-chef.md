# tonbistudio/sous-chef

⭐ 93 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tonbistudio/sous-chef) · 组织维护

**本地视频编辑器：AI 代理自动粗剪屏幕录制并配手动时间线**

面向长篇屏幕录制（教程、演示）的本地视频编辑器：AI 代理 Hermes 读取转录稿提出粗剪建议（口误、填充词、1.5 秒以上静音），并生成平滑缩放、字幕、HTML 动态图形与 YouTube 标题/描述/缩略图；每条建议需用户接受或拒绝，完整的手动时间线可修正代理结果。架构为 core/server/ui/desktop/mcp 多包结构，通过 MCP 工具与 Hermes 插件接入，转录由 WhisperX sidecar 进程完成，导出使用 ffmpeg。代理功能需单独安装 Hermes Agent，手动编辑器无它也可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 代理读转录稿提出粗剪建议，每条可接受或拒绝
- Teach Hermes 功能将用户剪辑偏好写入技能供后续粗剪遵循
- MCP 工具（project/transcript/edit_apply/render 等）加 Hermes 插件
- 转录删除词保留删除线可恢复；Windows/Linux 提供安装包

## 适用场景

- 剪掉教程录屏中的口误、填充词和长停顿
- 自动生成 YouTube 标题、描述与缩略图选项
- 录制画外音并做降噪/压缩/EQ 处理
- 远程代理通过隧道编辑本机项目

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A local video editor where an AI agent does most of the edit. Built for long-form
> L79:  itself). The manual editor works without it.

## 星数曲线

```mermaid
xychart-beta
    title "tonbistudio/sous-chef 星数(近 19 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 101
    line [4, 5, 6, 7, 10, 35, 50, 66, 73, 77, 80, 82, 87, 88, 89, 91, 92, 93, 93]
```

2026-11-28 4 → 2026-12-27 93（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2152c82878a5` · [字段定义](../../DATASET.md)*

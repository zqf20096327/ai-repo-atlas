# yurijmikhalevich/rclip

⭐ 1,092 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**终端本地离线图片搜索：自然语言或示例图检索文件夹**

面向终端用户的命令行图片搜索工具，对本地目录及子目录建索引，支持自然语言文本查询、示例图（路径或 URL）查询及多查询加减与权重组合，输出相似度分数与文件路径。提供交互式 TUI、Kitty/Ghostty 等终端内的结果预览、`--json` 供脚本与 AI agent 调用、`-0/-f` 输出对接 xargs/feh 等 Unix 工具。首次运行按图片量建索引，后续仅增量更新。模型本地运行，数据不离开本机，可在 NAS 与 SSH 无头环境使用。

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

- 自然语言、示例图或两者组合（加减与权重前缀）的相似度搜索
- 本地离线运行，索引留在本机，无需导入照片库或上传
- 支持 SSH/NAS 使用，结果可管道到 xargs/feh，`--json` 供脚本与 agent 调用
- Kitty graphics 终端的交互式 UI 与图片预览，支持复制/下载

## 适用场景

- 不建照片库直接按内容搜本地和 NAS 上的图片文件夹
- SSH 到无头服务器上检索远程目录的图片
- 在脚本里用 --json 或管道把搜索结果交给其他工具处理
- 给 AI agent 安装技能让其代为执行图片搜索

## 场景标签

`语义搜索` `图像视频处理` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L7: **Runs on your machine. Works over SSH. Pipes into Unix tools.**
> L25: - **Nothing leaves your machine.** Unlike cloud photo search, the model runs locally and the index stays on your co

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1053 --> 1094
    line [1056, 1058, 1060, 1062, 1064, 1067, 1070, 1071, 1072, 1073, 1077, 1080, 1079, 1080, 1081, 1083, 1085, 1086, 1089, 1091]
```

2026-11-19 1,056 → 2026-12-18 1,091（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `95345e121772` · [字段定义](../../DATASET.md)*

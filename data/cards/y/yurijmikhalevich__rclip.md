# yurijmikhalevich/rclip

⭐ 1,098 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**终端本地离线图片搜索工具：用自然语言或示例图检索文件夹**

以 CLI 形式在本地运行的图片搜索工具：用 CLIP 类模型对目录中图片建立索引，支持自然语言文本查询、以图搜图以及多查询加减与权重组合，输出带相似度分数的文件路径列表。索引与搜索均在用户机器上完成，不导入或上传图片库；结果可经 --json 供脚本与 AI agent 调用，也可管道到 xargs/feh 等 Unix 工具。提供 Linux/macOS/Windows 安装包及 Snap/PyPI 渠道；macOS 仅支持 Apple Silicon，Windows 需 10 及以上。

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

- 自然语言文本查询、以图搜图（本地路径或 URL）及多查询加减与权重组合
- 增量索引：后续运行只处理新增/变更图片，支持 --index-only 预建索引
- --json 输出供脚本与 AI agent 集成，并提供 Claude Code 等 agent skill 安装
- 交互式终端 UI（需支持 Kitty graphics 的终端）与结果预览

## 适用场景

- 不用导入照片库，直接在本地文件夹或 NAS 上按内容搜图
- 通过 SSH 在无头服务器上搜索图片并管道到其他命令
- 写脚本批量筛选相似图片（feh 缩略图、xargs 打开等）
- 让 AI agent 通过 skill/--json 调用本地图片搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L25: - **Nothing leaves your machine.** Unlike cloud photo search, the model runs locally and the index stays on your co
> L26: - **Built for the terminal.** Use it over SSH on a headless server, pipe results into `xargs` or `feh`, or call it 

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 20 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1055 --> 1095
    line [1058, 1060, 1062, 1064, 1067, 1070, 1071, 1072, 1073, 1077, 1080, 1079, 1080, 1081, 1083, 1085, 1086, 1089, 1091, 1092]
```

2026-11-20 1,058 → 2026-12-19 1,092（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a1fb1e8961b2` · [字段定义](../../DATASET.md)*

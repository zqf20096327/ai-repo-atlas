# yurijmikhalevich/rclip

⭐ 1,086 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**本地离线的终端图片搜索工具：用自然语言或示例图搜本地照片**

面向终端用户的本地图片搜索命令行工具：在指定目录及其子目录内，用自然语言、示例图片或两者组合查询图片，按相似度排序输出结果。模型在本地运行（OpenCLIP ViT-B/32），索引保留在本机，无需上传或导入照片库。首次运行需对目录建索引（约 7 分钟/5 万张，视 CPU），后续只增量更新。支持多查询加减与权重、结果预览、JSON 输出、管道到 xargs/feh 等工具，交互式 UI 需要 Kitty 图形协议支持；macOS 仅支持 Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言与示例图组合查询，支持加减与权重（如 2: 前缀）
- 本地运行 OpenCLIP ViT-B/32 模型，数据不出本机，可经 SSH 使用
- 提供 --json/--null/--filepath-only 输出，可管道接入 Unix 工具与脚本
- 支持 jpg/png/RAW 等 14+ 种常规格式与多种 RAW 格式的索引

## 适用场景

- 在不导入照片库的情况下按内容搜索本地照片文件夹
- 通过 SSH 在无头服务器或 NAS 上检索图片
- 在脚本或 AI agent 中调用搜索并以 JSON 获取结果
- 用示例图片做相似图检索并管道给 feh/xargs 等工具

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L236: **rclip** currently uses OpenCLIP's ViT-B/32 model, based on OpenAI's CLIP architecture, to embed images and text 
> L26: - **Built for the terminal.** Use it over SSH on a headless server, pipe results into `xargs` or `feh`, or call it 

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 1039 --> 1089
    line [1043, 1045, 1052, 1056, 1058, 1060, 1062, 1064, 1067, 1070, 1071, 1072, 1073, 1077, 1080, 1079, 1080, 1081, 1083, 1085, 1085]
```

2026-11-15 1,043 → 2026-12-14 1,085（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `1348b0e4a9ec` · [字段定义](../../DATASET.md)*

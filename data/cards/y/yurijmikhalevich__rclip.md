# yurijmikhalevich/rclip

⭐ 1,085 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**终端本地离线图片语义搜索工具：自然语言或示例图找图**

以命令行运行的本地图片搜索工具，对当前目录及子目录建立索引，支持自然语言查询、以图搜图，以及文本与图像查询的加减与权重组合；索引与推理全部在本机完成，文件不上传。输出支持纯路径、NUL 分隔、JSON 等模式，可管道接入 xargs、feh 等工具并供 AI agent 调用；在支持 Kitty 图形协议的终端提供交互式 UI 与结果预览。首次运行需索引，耗时可观数分钟至数小时；macOS 仅支持 Apple Silicon，HEIC 需系统安装编解码器。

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

- 本地离线运行，索引与模型均不离开本机，支持 SSH 场景
- 文本查询、图像查询可加减组合并带权重（如 2:cat）
- 多种输出模式（--json/--null/--filepath-only）便于脚本与 AI agent 调用
- 基于 OpenCLIP ViT-B/32 模型做图文共享空间嵌入与相似度排序

## 适用场景

- 不导入相册应用、直接在本地文件夹按内容语义搜图
- 在无图形界面的服务器上通过 SSH 搜索图片
- 把搜索结果管道给 xargs/feh 等工具批量处理
- 在脚本或 AI agent 中以 JSON 形式消费搜索结果

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L243: **rclip** currently uses OpenCLIP's ViT-B/32 model, based on OpenAI's CLIP architecture, to embed images and text 
> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L26: - **Built for the terminal.** Use it over SSH on a headless server, pipe results into `xargs` or `feh`, or call it 

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 1038 --> 1089
    line [1042, 1043, 1045, 1052, 1056, 1058, 1060, 1062, 1064, 1067, 1070, 1071, 1072, 1073, 1077, 1080, 1079, 1080, 1081, 1083, 1085]
```

2026-11-14 1,042 → 2026-12-13 1,085（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c64be92ebc9c` · [字段定义](../../DATASET.md)*

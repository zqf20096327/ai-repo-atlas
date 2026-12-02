# yurijmikhalevich/rclip

⭐ 1,073 · Rust · MIT · 推送 2026-12-01 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**终端本地离线图片语义搜索工具：自然语言或示例图检索照片**

命令行图片搜索工具，对当前目录及子目录建索引后按文本描述、示例图片或两者组合（支持加减与权重）排序返回相似图片，全程本地运行、无需上传或导入照片库。使用 OpenCLIP ViT-B/32 模型在本机嵌入图像与文本并按相似度排序。提供交互式终端 UI（需 Kitty 图形支持的终端）、结果预览、xargs/feh 管道输出及供脚本与 AI agent 调用的 --json 模式。首次索引耗时不等（5 万张约 7 分钟，M1 Max）。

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

- 自然语言、示例图或组合查询的本地图片语义搜索，支持加减与权重前缀
- --json 输出供脚本与 AI agents 调用，可与 xargs/feh 等 Unix 工具配合
- 交互式终端 UI 与 Kitty 图形预览，支持 SSH 远程使用
- 索引增量更新，仅处理新增或变更图片

## 适用场景

- 在本地磁盘、外接硬盘或 NAS 上按内容检索照片
- 通过 SSH 在无头服务器上搜索图片目录
- 在脚本或 AI agent 中用 --json 批量筛选相似图片

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L243: **rclip** currently uses OpenCLIP's ViT-B/32 model, based on OpenAI's CLIP architecture, to embed images and text 

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 21 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 1020 --> 1077
    line [1028, 1030, 1033, 1024, 1041, 1043, 1042, 1043, 1045, 1052, 1056, 1058, 1060, 1062, 1064, 1067, 1070, 1071, 1072, 1073, 1073]
```

2026-10-30 1,028 → 2026-12-02 1,073（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `8033ea56bade` · [字段定义](../../DATASET.md)*

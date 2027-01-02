# yurijmikhalevich/rclip

⭐ 1,158 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**终端本地离线图像搜索工具：自然语言或示例图找图**

在本地文件夹（含 NAS、外接盘）上按内容搜索图像的命令行工具：支持自然语言查询、以图搜图及多查询加减组合与权重前缀，运行时对目录建索引并增量更新后退出，无需导入照片库或上传文件。结果可排序输出 JSON 供脚本与 AI agent 调用，支持管道接入 xargs/feh，交互式 UI 依赖支持 Kitty 图形协议的终端。安装覆盖 apt/dnf/zypper、Unraid、brew、scoop、snap、cargo、PyPI 等。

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

- 自然语言、示例图或二者组合（加减与权重）查询本地图片
- 本地运行、索引留在本机，可在 SSH 无头服务器上使用
- --json 输出带 score/filepath，可接入脚本与 AI agent skill
- 交互式网格 UI：浏览、预览、复制与下载（Kitty/Ghostty/iTerm2/Konsole）

## 适用场景

- 不导入照片库，直接在本地磁盘或 NAS 中按内容找图
- 通过 SSH 在无头服务器上搜索图片目录
- 脚本中将搜索结果管道给 xargs/feh 批量处理
- 让 Claude Code 等 AI agent 通过 skill 调用图像搜索

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L7: **Runs on your machine. Works over SSH. Pipes into Unix tools.**
> L11: rclip "an orange cat"

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1069 --> 1166
    line [1077, 1080, 1079, 1080, 1081, 1083, 1085, 1086, 1089, 1091, 1092, 1098, 1104, 1113, 1116, 1119, 1121, 1122, 1124, 1145, 1153, 1158, 1158]
```

2026-12-04 1,077 → 2027-01-02 1,158（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a41b91b1c853` · [字段定义](../../DATASET.md)*

# yurijmikhalevich/rclip

⭐ 1,089 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yurijmikhalevich/rclip) · 个人维护

**本地离线的终端图片语义搜索工具**

以终端命令形式运行的本地图库搜索工具：用自然语言或示例图片（或两者组合加减查询）在指定目录及子目录中按语义相似度排序图片，无需打标或导入照片库。模型本地运行，索引保留在本机，支持 SSH 场景；结果可通过 --json 供脚本与 AI agent 调用，可管道到 xargs/feh 等 Unix 工具。提供 Linux/macOS/Windows 多种安装途径；交互式 UI 与预览需支持 Kitty 图形协议的终端，macOS 仅支持 Apple Silicon。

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

- 自然语言、示例图或组合加减的语义图片搜索
- 本地运行与本地索引，结果可经 SSH 使用
- --json 输出供脚本与 AI agent 调用
- 交互式终端 UI 与 Kitty 图形协议预览

## 适用场景

- 在本地或 NAS 的大批量照片文件夹中按内容找图
- 以一张示例图找出库中的相似图片
- 在脚本或 agent 中以 JSON 结果批量处理图片
- 通过 SSH 在无头服务器上检索图片

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Search any folder by what its images contain. Use natural language, an example image, or both – without tagging, upl
> L11: rclip "an orange cat"
> L26: - **Built for the terminal.** Use it over SSH on a headless server, pipe results into `xargs` or `feh`, or call it 

## 星数曲线

```mermaid
xychart-beta
    title "yurijmikhalevich/rclip 星数(近 21 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1041 --> 1090
    line [1045, 1052, 1056, 1058, 1060, 1062, 1064, 1067, 1070, 1071, 1072, 1073, 1077, 1080, 1079, 1080, 1081, 1083, 1085, 1086, 1086]
```

2026-11-17 1,045 → 2026-12-16 1,086（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d7375d49a76e` · [字段定义](../../DATASET.md)*

# slive777/OpenAver

⭐ 391 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/slive777/OpenAver) · [官网](https://openaver.slive.uk/about) · 个人维护 · 中文 README

**JAV 元数据刮削与片库浏览桌面应用，为 Jellyfin/Emby/Kodi 生成 NFO 和封面**

面向本地影片收藏的桌面应用：把影片文件夹扫成封面墙，从 JavBus、JavDB、DMM 等 8 个来源刮削元数据，生成播放器可识别的 NFO 与封面，支持接 Metatube 扩展 30+ 来源。可读取 JavSP 等工具整理过的既有 NFO 收藏，不改名不删除影片。提供女优/标签别名、片库统计图表、`.strm` 唯读来源、REST API；AI 功能为可选项：Ollama/Gemini/Claude/OpenAI 端点翻译片名，Claude Code/Cursor 等 function-calling 工具经本地 API 操作片库。安装提供一行脚本、安装包或源码运行，免 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个内置刮削来源 + Metatube 联邦（30+ 来源）+ AI 生成自定义来源规则
- 读取 JavSP/MDCX/EverAver 及 Jellyfin/Emby 整理过的 NFO+封面收藏
- 女优/标签跨语言别名合并，女优墙按属性排序筛选
- REST API 与 /api/capabilities 供 function-calling AI 工具操作

## 适用场景

- 把本地 JAV 收藏整理成 Jellyfin/Emby/Kodi 可识别的片库
- NAS 或云端挂载的收藏不复制原档也能进播放器
- 用封面墙按女优、标签浏览和筛选既有收藏
- 让 Claude Code 等 AI 工具批量整理片库、加标签、收藏女优

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: 把放片的資料夾指給 OpenAver，它會做成一面封面牆：點封面看劇照和標籤，點女優看她的所有片，點標籤找同類；資料不全按一下就從網路補上。
> L44: |**AI 操作**|Claude Code/Cursor 等 AI 工具可以直接下指令整理片庫|
> L45: |**AI 翻譯**|Ollama（本地免費）/Gemini/Claude/OpenAI 相容端點|

## 星数曲线

```mermaid
xychart-beta
    title "slive777/OpenAver 星数(近 20 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 363 --> 393
    line [365, 366, 367, 369, 371, 373, 375, 377, 378, 379, 380, 382, 383, 384, 385, 387, 388, 390, 391, 391]
```

2026-11-17 365 → 2026-12-16 391（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `7134160b98ea` · [字段定义](../../DATASET.md)*

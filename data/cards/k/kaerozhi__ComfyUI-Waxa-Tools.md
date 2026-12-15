# kaerozhi/ComfyUI-Waxa-Tools

⭐ 4 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/kaerozhi/ComfyUI-Waxa-Tools) · 个人维护 · 中文 README

**ComfyUI 资产管理插件：检索评分批量整理并一键发布 Civitai**

面向 ComfyUI 用户的资产管理插件，补足出图后的检索、整理与发布环节。提供独立资产浏览器（搜索、评分、标签筛选、文件夹树）、灯箱详情、批量操作（删除/归档/加标签）、图片拼接与 2–20 段视频拼接成片（走 ffmpeg）、按模板自动整理输出目录，以及 Civitai 一键发布与 PicList 图床上传。附带 Model Name Extractor 节点从模型路径生成保存前缀。安装为 git clone 到 custom_nodes，无额外 pip 依赖，但需 ComfyUI 开启 --enable-assets 资产系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立资产浏览器：检索、评分、标签筛选与文件夹树懒加载
- 一键发布 Civitai（需 Full access API Key）与 PicList 上传
- 2–9 张图片按比例分行拼接、2–20 段视频时间轴拼接并导出 FCP7 XML 工程
- 按模板变量自动整理输出目录，支持 dry-run 预览

## 适用场景

- 在几万张历史出图中按标签、评分、底模检索上周用某底模出的图
- 批量给生成结果打分打标签并归档到子目录
- 把生成的图直接发布到 Civitai 或上传 PicList 插进博客
- 在手机/平板上通过局域网浏览和管理 ComfyUI 资产库

## 场景标签

 · 领域:AIGC 工作流工具/资产管理

## 证据(README 行号)

> L5: 给 ComfyUI 补上「出图之后」的那一段：一个能翻全库、能打分打标签、能批量收拾、能一键发到 Civitai 或本机 PicList 图床的资产管理器，外加一个把模型名变成规范保存路径的小节点。
> L17: 所以这个包不做节点堆砌，只在三个方向上补工具：**能检索**（独立资产浏览器 + 侧车索引）、**能整理**（模板化归档）、**能输出**（Civitai 发布、PicList 上传、模型名规范化）。所有功能共用一个前提：Comf
> L206: 这一项是**硬依赖**，不是建议：`--enable-assets` 才会启用 ComfyUI 的 `/api/assets`、把磁盘文件登记成带 UUID 的资产。没开时首页、灯箱缩略图这些仍能看，但列表为空、评分和标签没有东

## 星数曲线

```mermaid
xychart-beta
    title "kaerozhi/ComfyUI-Waxa-Tools 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-15 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a8c912850e12` · [字段定义](../../DATASET.md)*

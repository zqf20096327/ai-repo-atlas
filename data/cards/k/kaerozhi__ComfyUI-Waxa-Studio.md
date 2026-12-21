# kaerozhi/ComfyUI-Waxa-Studio

⭐ 8 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/kaerozhi/ComfyUI-Waxa-Studio) · 个人维护 · 中文 README

**ComfyUI 资产管理插件：检索打标、多版本与一键发布**

以 ComfyUI custom_nodes 形式安装的插件包，补足图像生成后的资产管理环节：提供独立资产浏览器页面（搜索、评分、标签、文件夹树、多版本集归组）、灯箱详情与批量操作（含 2–9 张拼图、2–20 段视频拼接成片）、模板化自动整理输出目录、Model Name Extractor 保存前缀节点，以及项目视图分镜时间轴（可导出 MP4、Resolve/Premiere XML、剪映草稿）。发布到 Civitai 与上传 PicList 为可开关联动项，需 API Key 或本机 PicList 服务。安装仅需 git clone，无额外 pip 依赖，但 ComfyUI 需以 --enable-assets 启动。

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

- 资产浏览器支持搜索、评分、标签筛选与多版本集自动归组（按 job_id）
- 一键发布 Civitai（快速/窗口两种方式）与 PicList 图床上传，均可开关
- 批量拼接：2–9 张图片拼图、2–20 段视频成片，可导出 FCP7 XML 工程文件
- 项目视图按项目>单集>幕>场景>片段>版本编排分镜，引用资产库无需复制文件

## 适用场景

- 在几万张 ComfyUI 生成图中按底模、标签、评分快速定位
- 把生成结果整理归档并一键发布到 Civitai
- 博客写作时把图片直接上传 PicList 图床
- 用分镜时间轴组织项目素材并导出到 Resolve/Premiere/剪映

## 场景标签

 · 领域:AI 绘图工作流工具

## 证据(README 行号)

> L5: 给 ComfyUI 补上「出图之后」与「项目剪辑」的那一段：一个能翻全库、打分打标签、管理多版本、一键发布到 Civitai 或本机 PicList 图床的资产管理器，以及无独立文件夹、直接引用资产库的分镜时间轴工作区（**项目视图
> L17: 所以这个包不做节点堆砌，只在三个方向上补工具：**能检索**（独立资产浏览器 + 侧车索引）、**能整理**（模板化归档）、**能输出**（Civitai 发布、PicList 上传、模型名规范化）。所有功能共用一个前提：Comf
> L228: cd <ComfyUI>/custom_nodes

## 星数曲线

```mermaid
xychart-beta
    title "kaerozhi/ComfyUI-Waxa-Studio 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 4 --> 9
    line [5, 8, 8]
```

2026-12-16 5 → 2026-12-21 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4fa42993cf68` · [字段定义](../../DATASET.md)*

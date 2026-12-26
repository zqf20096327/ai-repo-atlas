# lidge-ai/ima2-gen

⭐ 957 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lidge-ai/ima2-gen) · [官网](https://lidge-ai.github.io/ima2-gen/) · 组织维护 · 中文 README

**本地优先的图像视频生成工作室，供人和编码代理使用**

在本地运行一个小型服务器的视觉生成运行时与工作室：生成、分支（节点图）与清理（Canvas 模式抠图、SVG 矢量化）图像和视频，所有结果连同提示词、耗时与参数保存在 ~/.ima2/generated。通过浏览器、Mac 应用、CLI 或编码代理技能（3 个 Markdown skill）使用；视频生成需 Grok OAuth，CLI 未设默认模型时以 NO_DEFAULT_MODEL 失败以防止静默切换计费通道。支持 npm、安装包与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点图分支：每个分支记录父节点，结果按请求 ID 回填
- Canvas 模式：标注、擦除、抠图导出真实 alpha，支持栅格转 SVG 矢量
- Grok OAuth 与 Storyboard 模式的文生视频/图生视频及角色场景一致性
- 面向编码代理的三个 Markdown 技能（Core/Frontend/UI/UX）

## 适用场景

- 在本地机器上用多个服务商生成和编辑图像与视频
- 用节点图把一张好图分支成多个方向变体
- 让编码代理通过 skill 文件调用图像与视频工作流
- 从扁平栅格图描摹生成 SVG 矢量资产

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L47: `ima2-gen` is a local-first visual generation runtime and studio for people and coding agents, with reproducible im
> L164: ima2-gen ships three Markdown skills that coding agents load for structured image, video, frontend-asset and desig
> L181: |Lane|Auth|Images|Video|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "lidge-ai/ima2-gen 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 915 --> 959
    line [918, 921, 920, 922, 924, 925, 926, 932, 934, 938, 942, 946, 948, 950, 952, 953, 955, 956, 956]
```

2026-11-27 918 → 2026-12-26 956（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `edc848959cdd` · [字段定义](../../DATASET.md)*

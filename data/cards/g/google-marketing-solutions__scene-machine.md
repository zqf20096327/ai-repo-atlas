# google-marketing-solutions/scene-machine

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/google-marketing-solutions/scene-machine) · 组织维护

**广告与创意团队：把产品图片变成生成式 AI 视频广告**

基于 Google Cloud 的开源工作台，通过分镜驱动流程生成视频广告：Gemini 根据上传图片与业务上下文生成分镜脚本，Veo 并行执行文生视频/图生视频，用户逐场景迭代提示词，再进行转场、音轨与品牌贴片合成，最后渲染导出 MP4 并保留历史版本。部署依赖启用计费的 GCP 项目，通过 IAP 限制访问，项目数据在所有准入用户间共享，无按用户隔离。提供本地开发模式，无需登录即可在本地运行 UI 与后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Gemini 生成分镜 + Veo 并行图生视频的完整工作流
- 四阶段流程：分镜生成、逐场景迭代、合成、渲染导出
- 非破坏性时间线编辑与多版本历史面板
- IAP 访问控制与麦克风听写输入

## 适用场景

- 把零售/外卖/旅行的产品图快速转成视频广告
- 作为视频原型平台分享并迭代创意
- 团队协作批量并行生成视频场景

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L6: Scene Machine is a Google Cloud-based, open-source workbench that leverages
> L19:  Gemini for intelligent prompt
> L130: - Agent Platform API ( aiplatform.googleapis.com ): Used for accessing Gemini

## 星数曲线

```mermaid
xychart-beta
    title "google-marketing-solutions/scene-machine 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 49, 50, 51, 52, 52]
```

2026-11-20 46 → 2026-12-19 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `e3231ca1769e` · [字段定义](../../DATASET.md)*

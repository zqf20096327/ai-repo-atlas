# tarsluna/autonomous-creative-factory

⭐ 4 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tarsluna/autonomous-creative-factory) · 个人维护

**本地运行的 Meta 广告素材生成工厂，面向广告营销人员**

在本机运行的 Meta 广告素材生成应用：用户录入品牌信息（报价、受众、语气、风格、logo、产品照片），选择模板后由 AI 生成文案、图像、短视频、motion design 与剧情类广告，并做质量控制。提供 60 个模板（42 静态、7 视频、5 motion、6 drama），模型调用走 VidLab 或 Kie 的自有 API key，文本/图像也可经本地 Claude Code/Codex 订阅完成；whisper 与 ffmpeg 在本地负责听写与剪辑。界面为法语，广告文案支持法语和英语。数据存于本地目录，服务器仅监听 127.0.0.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 个广告模板：42 静态、7 视频、5 motion design、6 drama
- 品牌上下文从 A 到 Z 录入，含 logo、配色、产品照片
- 模型接入自带 VidLab/Kie key，或复用 Claude Code/Codex 订阅
- 花费前置控制：数字需有出处，付费中断的生成可续跑不重复扣费

## 适用场景

- 为 Meta 平台批量生成法语/英语广告素材
- 将品牌资料沉淀后按模板持续产出广告创意
- 本地管理广告生成流程并控制每条素材成本

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Une usine à publicités Meta qui tourne sur ton ordinateur. Tu charges une marque de A à Z (offre, cible, ton, style,
> L7: > *A local Meta ads creative factory: load a brand (offer, audience, tone, style, documents, logo, product photos), 

## 星数曲线

```mermaid
xychart-beta
    title "tarsluna/autonomous-creative-factory 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1892e4413d2b` · [字段定义](../../DATASET.md)*

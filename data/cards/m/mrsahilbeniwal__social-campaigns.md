# mrsahilbeniwal/social-campaigns

⭐ 11 · Shell · MIT · 推送 2026-04-10 · [GitHub](https://github.com/mrsahilbeniwal/social-campaigns) · 个人维护

**IDE 内运行的 AI 技能：读取代码库生成品牌社媒内容**

以 AI 编码助手技能形式分发：扫描代码库（CSS、Tailwind 配置、落地页文案、定价页、README）提取品牌要素，用 web search 研究竞品，生成内容策略与图片、文案、标签、发布日历，输出到项目内 social-campaign/ 目录。流程分 6 个阶段，每阶段间设人工确认门槛，支持 6 种活动模式与 12 条命令，并能检测宿主工具可用能力后自适应（无图像生成时保存提示词）。通过安装脚本或 git clone 部署到 skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 CSS/Tailwind/文案/定价页自动提取品牌画像
- 6 阶段流程，每阶段间设人工审批门槛
- 6 种活动模式（全量/发布/刷新/单帖/竞品分析/内容复用）
- 按宿主工具能力自适应：无图像生成则输出 Midjourney/DALL-E 提示词

## 适用场景

- 为 SaaS 产品生成 LinkedIn/Twitter 推广内容
- 为电商品牌批量生成 Instagram 帖子与策略
- 产品发布前生成 14 天发布序列内容
- 将博客、文档、changelog 转成社媒帖

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: An AI skill that scans your project, understands your brand, researches competitors, builds a marketing strategy, an
> L23: Social Campaign fills that gap. It's an AI skill that lives in your code editor and does what a social media agency

## 星数曲线

```mermaid
xychart-beta
    title "mrsahilbeniwal/social-campaigns 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-11"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-02 10 → 2026-12-11 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `dcc76ccdb2f6` · [字段定义](../../DATASET.md)*

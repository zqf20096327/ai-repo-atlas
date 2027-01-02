# pixgt-ai/pixgt-skills

⭐ 7 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/pixgt-ai/pixgt-skills) · [官网](https://www.pixgt.cn) · 组织维护 · 中文 README

**给电商卖家的 AI 商品图/视频生成 Agent Skill 与 CLI**

PixGT / 流光AI 企业版 Open API v1 的官方 Agent Skill 和零依赖 Python 3 CLI：将商品照片生成为最多 8 个模块的电商图片套件（覆盖 14 个平台、18 种语言）、自由商拍编辑图与商品展示视频，支持 CSV/JSON 批量 SKU 处理、费用预估、幂等防重复扣费与失败重试。面向使用 Claude Code、Codex、Cursor 等 AI 编码代理或 CI 流水线的电商团队，云端生成需消耗账户积分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一张照片生成最多 8 个模块的商品图套件，覆盖 14 个平台与 18 种语言
- 展示视频生成支持 MAGI-2、HappyWan、Seedance 2.5、Hailuo 3 等模型
- 零依赖纯标准库 CLI，SHA-256 上传去重、Idempotency-Key 防重复扣费
- 支持 --estimate-only 免费预估费用与 batch 断点续跑

## 适用场景

- 为 Amazon/TikTok Shop 等平台批量生成商品列表图片套件
- 把商品照片转成 9:16 竖版短视频用于社媒投放
- 用自然语言让 AI 编码代理代为生成商拍图与视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L43: **PixGT Skills (`pixgt-skills`)** is the official **Agent Skill** and **zero-dependency Python 3 CLI** for the PixG
> L47: - **One Photo → Full Listing Suite (`pixgt suite`)**: Generate up to **8 structured e-commerce modules** (`main_ima
> L49: - **AI Product & Fashion Showcase Videos (`pixgt video`)**: Transform product or lookbook images into ready-to-post

## 星数曲线

```mermaid
xychart-beta
    title "pixgt-ai/pixgt-skills 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-23 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `3a4482d4dac7` · [字段定义](../../DATASET.md)*

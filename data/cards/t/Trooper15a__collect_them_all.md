# Trooper15a/collect_them_all

⭐ 18 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Trooper15a/collect_them_all) · 个人维护

**给 TCG 收藏者的自托管卡牌收藏追踪器，带手机端 AI 扫卡识别**

自托管的集换式卡牌（Pokemon、万智牌、游戏王等）收藏组合追踪 Web 应用：多组合成本与盈亏计算、每日价格自动更新（TCGPlayer/CardMarket）、开盒记录、多币种与 CSV 导入导出。卡牌识别由自训练的 EfficientNet-B0 模型完成，浏览器端 ONNX Runtime Web 生成 embedding，服务端以余弦相似度匹配；另提供树莓派摄像头或 JPEG 上传的卡况预评级。需 Node.js 从源码运行，重训模型需 Python/GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端 ONNX 推理的卡牌扫描，识别后上传 embedding 由服务端余弦相似度匹配
- 支持 8+ 种卡牌游戏，含日文 Pokemon 卡与 CardMarket 定价
- 自训练 EfficientNet-B0 模型，随仓库附预训练权重，可一键更新索引而无需重训
- PWA 可安装到手机主屏，支持 Tailscale 远程访问

## 适用场景

- 用手机摄像头快速扫入整叠卡牌建立收藏组合
- 追踪卡牌每日价格与组合盈亏
- 开盒时记录抽卡并实时计算系列 ROI

## 场景标签

`知识库管理` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: A free, open-source TCG portfolio tracker with an **AI-powered card scanner**. Image processing runs in your browser
> L11: - **AI Card Scanner** — Point your phone camera at a card. The browser creates an image embedding and sends it to t
> L12: - **Portfolio Tracking** — Multiple portfolios, cost basis tracking, gain/loss calculations, daily price history ch

## 星数曲线

```mermaid
xychart-beta
    title "Trooper15a/collect_them_all 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 19
    line [12, 14, 16, 18, 18]
```

2026-12-23 12 → 2027-01-01 18（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 low · 依据 README sha `e6a332e601bb` · [字段定义](../../DATASET.md)*

# muchen0240123/creator-studio

⭐ 3 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/muchen0240123/creator-studio) · 个人维护 · 中文 README

**跨境电商团队的 AI 商品图自托管生成与批量生产平台**

面向跨境电商团队与独立卖家的自托管 AI 商品图工作台：提供单品多轮对话式修图（支持参考图上传、风格预设、对比查看），以及 Excel/WPS 驱动的多 SKU 批量渲染与 ZIP 导出。流水线为 Pre-VLM 视觉分析 → 分镜规划 → 图像生成 → Post-VLM 质检，失败自动重试并原子退还积分。平台含多用户认证、积分记账与卡密兑换、签名素材库、6 页签管理后台，支持 RU/EN/ES/ZH 四语言本地化与 4 种宽高比输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Excel（含 WPS DISPIMG 嵌入图）导入的多 SKU 批量生产工厂
- Pre-VLM 分析 → Planner 分镜 → Image Gen → Post-VLM 质检的自动化流水线
- 多 Provider API 网关：Gemini、OpenAI 兼容/通义、火山方舟（豆包 Seedream）、MiniMax，带 Fernet 加密、加权路由与熔断
- 积分原子记账、卡密兑换与 HMAC 签名素材库

## 适用场景

- 为商品批量生成多语言电商排版图或无文字素材
- 通过对话式修图迭代单品主图与场景图
- 团队内自托管部署并按积分管理成员用量

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L21: **Creator Studio** (`v1.0.0`) is a production-ready, self-hosted AI product imagery workstation built for cross-bor
> L24: - **Automated AI Director Pipeline**: Runs `Pre-VLM` visual analysis → `Planner` shot compilation → `Image Gen` ren
> L25: - **Multi-Provider AI Gateway**: Unified adapter pool supporting **Google Gemini**, **OpenAI-compatible / Qwen (Das

## 星数曲线

```mermaid
xychart-beta
    title "muchen0240123/creator-studio 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4f6495c8266e` · [字段定义](../../DATASET.md)*

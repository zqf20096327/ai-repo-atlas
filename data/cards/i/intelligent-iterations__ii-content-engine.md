# intelligent-iterations/ii-content-engine

⭐ 19 · HTML · MIT · 推送 2026-08-08 · [GitHub](https://github.com/intelligent-iterations/ii-content-engine) · 组织维护

**面向内容创作者的 AI 视频与轮播图生成及自动发布引擎**

在 Claude Code 或 Codex 中打开仓库后，用自然语言描述需求，由 agent 完成选题研究、模板选择、素材生成、配文与排期发布。生成由 Grok 驱动，支持 xAI API key 或复用 Chrome 浏览器会话 Cookie，可无 API key 生成；发布到 TikTok/Instagram/X 依赖各平台已保存 Cookie。模板优先设计使创意可复用，另有 xAI 花费追踪、月度预算与硬上限，以及 Docker 构建辅助命令。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Grok 生成图片与视频，支持 API key 或浏览器 Cookie 会话两种认证
- 模板优先：创意沉淀为可复用格式而非一次性 prompt
- 排期发布队列覆盖 TikTok、Instagram、X
- xAI 花费记录、月度预算告警与硬上限

## 适用场景

- 批量制作短视频、轮播图并自动发布到多个社媒平台
- 将爆款内容格式沉淀为可复用模板持续产出
- 控制 AI 生成与发布的月度 API 支出

## 场景标签

`视频生成` `图像生成` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: II Content Engine turns plain-English prompts into publish-ready videos and carousels for TikTok, Instagram, and X.
> L15: Everything is **template-first** — your ideas become reusable formats, not throwaway prompts. Generation is powered
> L97: 3. **Grok generates** images and video clips from the template's prompt contract

## 星数曲线

```mermaid
xychart-beta
    title "intelligent-iterations/ii-content-engine 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-12", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-06"]
    y-axis "stars" 14 --> 20
    line [15, 16, 17, 18, 19, 19]
```

2026-11-06 15 → 2026-12-06 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-30 · 置信度 high · 依据 README sha `50134d7411bd` · [字段定义](../../DATASET.md)*

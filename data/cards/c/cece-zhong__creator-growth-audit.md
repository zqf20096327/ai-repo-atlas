# cece-zhong/creator-growth-audit

⭐ 3 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cece-zhong/creator-growth-audit) · [官网](https://cece-zhong.github.io/creator-growth-audit/) · 个人维护 · 中文 README

**给内容创作者做跨平台数据审计与改稿方案的 AI Skill**

一个面向 YouTube、Instagram、TikTok、小红书、抖音、B 站等 7 个平台创作者的 AI Agent Skill：将运营数据（截图或 CSV）与封面、标题、0–5 秒开头、中段节奏配对，对比 Top 与 Bottom 内容提取共性，生成双语交互式 HTML 审计报告，含 Before/After 改写与下周拍摄计划。支持 6 种内容类型自适应策略、--previous 轮次对比、纯文本导出；数据全程本地处理不上传。可作为 AI Agent Skill 安装或直接以 Python CLI 运行示例数据。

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

- 对比 Top/Bottom 内容提取封面与 0–5 秒开头共性，输出 Before/After 逐秒改写脚本
- 支持 7 个平台（--platform）与 6 种内容类型自适应策略（--niche）
- 生成双语（中/英）零依赖自包含 HTML 报告，含进度对比卡（--previous）
- 100% 本地处理，截图与私密数据不上传外部服务器

## 适用场景

- 用 5–10 张后台截图快速诊断账号的漏斗与封面问题
- 逐秒拆解低完播视频的开头并获取改写口播稿
- 下周复检时对比上一轮报告验证 CTR 与留存改进

## 场景标签

`数据分析` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L7: An **AI Agent Skill** for creators across **YouTube, Instagram, TikTok, LinkedIn, Facebook, Xiaohongshu (RedNote), D
> L9: Instead of generic AI advice like *"improve your hook"* or *"post more consistently,"* `creator-growth-audit` pairs 
> L36: - **7 Global Platforms & Dual-Track Benchmarks**: Supports `--platform` (`youtube`, `instagram`, `tiktok`, `linkedi

## 星数曲线

```mermaid
xychart-beta
    title "cece-zhong/creator-growth-audit 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2b2ed9643f2a` · [字段定义](../../DATASET.md)*

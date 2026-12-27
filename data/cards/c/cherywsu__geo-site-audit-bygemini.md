# cherywsu/geo-site-audit-bygemini

⭐ 10 · 推送 2026-12-26 · [GitHub](https://github.com/cherywsu/geo-site-audit-bygemini) · 个人维护 · 中文 README

**面向 Gemini 的 GEO 网站审计技能：评估站点在 AI 搜索中的表现**

一套专为 Google Gemini Skills 编写的纯 Markdown 评估技能，不含可执行脚本，上传到 Gemini 后粘贴网站 URL 即可运行。通过 Gemini 实时网络搜索核验收录页面、实体一致性、评论与竞争对手引用池，按商业模式（本地服务/电商/B2B SaaS/创作者）自动调整六项加权维度的权重，输出 0-100 分、A+ 至 F 评级、数据可信度百分比、Top 5 快速改进建议与 5 分钟人工核验清单。需浏览器 DevTools 或服务器权限的项标记为 Manual Check Needed；支持英文与繁体中文/粤语输出。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Markdown 技能，无需脚本即可在 Gemini 对话环境中运行
- 基于实时网络搜索取证，未验证项以 Data Confidence % 透明标注
- 按四种商业模式自动调整六维评分权重
- 内置反模式过滤清单与 5 分钟人工核验清单

## 适用场景

- 粘贴网站 URL 获取 GEO 评分与改进建议
- 按电商/B2B/本地服务等模式获得定制权重评估
- 人工核验 JSON-LD、JS 禁用渲染等技能无法直接检查的项

## 场景标签

 · 领域:数字营销/AI 搜索优化

## 证据(README 行号)

> L6: An evidence-based **Generative Engine Optimization (GEO)** website audit skill built specifically for **Google Gemin
> L8: Upload this skill into Google Gemini, paste any website URL, and get a deep, commercially grounded evaluation of how
> L10: > **繁體中文簡介**：這是一套專為 **Google Gemini Skills** 設計的網站 GEO（生成式引擎優化）專業體檢技能（純 Markdown 架構，不含任何程式碼或腳本，完全兼容 Gemini 對話環境）。將此

## 星数曲线

```mermaid
xychart-beta
    title "cherywsu/geo-site-audit-bygemini 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 11
    line [5, 9, 10, 10]
```

2026-12-24 5 → 2026-12-27 10（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f70c270542ac` · [字段定义](../../DATASET.md)*

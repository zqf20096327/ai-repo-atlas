# soyenriquerocha/matriz-viralidad

⭐ 23 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/matriz-viralidad) · [官网](https://www.tododeia.com/community/matriz-viral) · 个人维护

**内容创作者用 Claude Code 代理分析爆款视频并生成脚本**

一个运行在 Claude Code 中的代理：通过 Apify 抓取指定账号（Instagram、TikTok、YouTube、X）的爆款视频，逐个观看后按 10 列（hook 类型、主题、格式、时长、情绪、CTA、RENDIMIENTO 等）整理成矩阵，用各账号 views 中位数计算表现倍数，提取重复模式，生成 5 个新脚本并模拟其效果。配套月度内容日历与每周例行流程。面向西班牙语内容创作者，支持西班牙语和英语。需要 Node 20+ 和 Apify 免费账号；可选 ffmpeg、watch skill 和 Gemini key 用于视频分析。每次运行都有美元支出上限，API key 由用户自己粘贴，不暴露给代理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Apify 抓取爆款视频并按 10 列矩阵整理
- 以账号 views 中位数为基准计算 RENDIMIENTO 表现倍数
- 三条视频分析路径：Gemini 音频、watch skill 转录、ffmpeg 本地帧
- 生成 5 个脚本并用独立验证代理审计矩阵

## 适用场景

- 分析竞品或对标账号的爆款内容模式
- 为自己的内容矩阵批量生成新脚本
- 规划月度内容日历并执行每周例行复盘

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L1: Matriz Viralidad: un agente de Claude Code que espía cuentas públicas con Apify, ve los videos, construye tu matriz 
> L12: Mucha gente publica "a ver qué pega". Matriz Viralidad es un agente que corre dentro de Claude Code y hace el traba
> L14:  matriz de 10 columnas , encuentra el patrón que se repite, escribe cinco guiones nuevos con ese patrón y los simul

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/matriz-viralidad 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-21", "2026-12-25", "2026-12-26", "2027-01-01"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-12-12 20 → 2027-01-01 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4c0647cca544` · [字段定义](../../DATASET.md)*

# melgarafael/youtube-growth

⭐ 25 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/melgarafael/youtube-growth) · 个人维护

**面向 YouTube 创作者的终端内 AI 增长代理插件**

以 Claude Code / OpenClaw 插件形式运行的 YouTube 频道增长工具：通过 YouTube 官方 API 读取频道真实数据，构建本地“第二大脑” vault（基于 Karpathy 方法），支撑选题、脚本、剪辑与 SEO/GEO 优化。工作流为 briefing→连接→enrichment→vault 四步；v1 版新增 11 个 agent 在 VPS 上完成视频剪辑流水线（Remotion 场景、EDL 校验），设三个人工确认门。凭据仅存本机 ~/.config 目录，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 YouTube 官方 API 读取频道真实数据并生成个性化 vault
- GEO 优化：面向被 ChatGPT/Perplexity/Google AI 引用而组织文本
- 11 个 agent 的 VPS 视频剪辑流水线，三个门控由用户决策
- 凭据仅存本地，不发送到第三方服务器

## 适用场景

- 基于频道真实数据做选题与内容策略规划
- 为视频生成 SEO/GEO 优化的元数据与文案
- 在 VPS 上由 agent 团队完成视频粗剪到 master

## 场景标签

`AI 写作` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L15: `youtube-growth` conecta no seu canal **de verdade** (pela API oficial do YouTube), lê seus dados reais e monta um 
> L88: **Requisitos:** Claude Code **ou** OpenClaw · um canal no YouTube · uma conta Google (pra criar o projeto no Google
> L137: - [x] **Fase 1 — Onboarding + Conexão** *(v0.1, live)* — briefing, conexão guiada do YouTube, enriquecimento do ca

## 星数曲线

```mermaid
xychart-beta
    title "melgarafael/youtube-growth 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 18 --> 26
    line [20, 19, 20, 23, 24, 25, 25]
```

2026-11-27 20 → 2026-12-26 25（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cb98ca1ab2e4` · [字段定义](../../DATASET.md)*

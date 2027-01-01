# TTDiang2/TT_AutoManga

⭐ 104 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/TTDiang2/TT_AutoManga) · 个人维护 · 中文 README

**从创意到漫画成页的自动化流水线：分镜→生图→排版→竖排CJK→PDF/ZIP**

自托管的漫画生产流水线：输入故事后依次完成分镜生成、AI 图像生成（经 SwarmUI）、页面组装（36 套模板）、CJK 竖排字排与 SFX/对白气泡、导出 PDF/ZIP（最高 4800×7200）。每一步以 36 个 MCP 工具、42 个 REST 端点、CLI 与 agent skill 暴露，AI agent 可全程接管，人也可在 Web UI 中手工润色，两者读写同一项目 JSON。生图需另行配置 SwarmUI；LLM 端点用于分镜与提示词增强，缺省时可手写分镜。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个 MCP 工具、42 个 REST 端点、CLI 与 agent skill 覆盖全流程，agent 可端到端驱动
- 原生 CJK 竖排排版，强制每列 ≥5 字并使用竖排标点形式
- 经 SwarmUI 支持 danbooru-tag（SDXL/Illustrious/NoobAI）与自然语言（qwen-image）模型族，可覆盖 model/LoRA/提示词格式
- 强制视觉 QC 循环：任意页面可按任意缩放渲染为 PNG 供 agent 或人检查

## 适用场景

- 把一段小说文本自动分镜并生成完整漫画页，导出 PDF/ZIP
- 让 AI agent 通过 MCP 接管从分镜到质检的全流程
- 在 Web UI 中手工调整分镜、气泡、分格并重新导出
- 制作中文竖排文字的条漫/页漫排版

## 场景标签

`图像生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L20: idea ──► storyboard ──► image generation ──► page assembly ──► lettering ──► PDF / ZIP
> L26: (36 MCP tools, 42 REST endpoints, a CLI and an agent skill), so an LLM agent
> L127: **Image generation needs SwarmUI** (optional, but it is the only way to

## 星数曲线

```mermaid
xychart-beta
    title "TTDiang2/TT_AutoManga 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 113
    line [10, 13, 97, 98, 99, 100, 102, 100, 102, 104, 104]
```

2026-12-17 10 → 2027-01-01 104（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `ed01d72164e8` · [字段定义](../../DATASET.md)*

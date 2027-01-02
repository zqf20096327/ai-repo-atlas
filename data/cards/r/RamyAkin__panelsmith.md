# RamyAkin/panelsmith

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/RamyAkin/panelsmith) · 个人维护

**在本地运行的 AI 漫画生成器：从主题到成页漫画**

Panelsmith 是一个在本机运行的开源漫画制作工具：输入主题后由文本模型写剧本、图像模型绘制角色表与分镜、并以矢量路径排版气泡与字幕，输出每页 PNG 与整本 PDF（1–30 页，每页 4–6 格，2000x3000px）。文本与图像模型均可选付费 API 或本地模型任意组合，通过 .env.local 配置，CLI 与 Web 应用共用同一流水线。要求 Node 22+；本地模型建议 16GB 内存与较新 GPU/Apple Silicon。状态为 MVP，含调用成本记录与预算上限机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 剧本→角色表→分镜→排字的完整流水线，角色一致性靠参考图传递
- 付费 API 与本地模型可任意混搭（Ollama/mflux/本地 OpenAI 兼容图像服务）
- 每页 PNG 与整本 PDF 导出，CLI 与 Web 应用同一流水线
- 调用级成本记录与 fail-closed 预算上限

## 适用场景

- 给一个主题生成 1–30 页的短篇漫画或漫画
- 全本地无密钥在 Mac 上用 Ollama+mflux 出漫画
- 用付费 API 快速生成并通过预算控制花费

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: An open-source comic maker that runs on your machine. Give it a topic and it produces a finished comic, from one pag
> L21: 1. A script, written by a text model. A one-page comic is written in one call. A longer comic starts with an outlin
> L51: Panelsmith needs a text model (script, and a vision check of each panel) and an image model. Each can be a paid API

## 星数曲线

```mermaid
xychart-beta
    title "RamyAkin/panelsmith 星数(近 12 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 11 --> 30
    line [12, 19, 24, 26, 28, 29, 27, 28, 27, 24, 25, 25]
```

2026-12-14 12 → 2027-01-02 25（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a7bb2f75d6e1` · [字段定义](../../DATASET.md)*

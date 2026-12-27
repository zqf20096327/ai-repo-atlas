# shanliuling/dsh-image-gen

⭐ 2,234 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/shanliuling/dsh-image-gen) · [官网](https://github.com/shanliuling/dsh-image-gen#readme) · 个人维护 · 中文 README

**DeepSeek Harness 对话内生图插件：批量生成、草图编辑、多模型对比**

dsh-image-gen 是 DeepSeek Harness 的图像生成插件，让对话中的 Agent 具备文生图、图生图、局部编辑与批量出图能力。核心机制包括：Agent 自动规划并逐张执行批量生成（单次最多 10 张，失败自动重跑）、读取画布选区实现圈选改图与草图转成图、从内置 500+ Prompt 灵感库检索并套用风格模板、并发调用多个 Provider 做横向对比。支持 Gemini、OpenAI、Seedream、DashScope、Grok Imagine、GLM-Image 及本地 ComfyUI，订阅账号登录可免 API Key。无限画布基于 tldraw，HTTPS 域名部署需配置 License Key；运行需 DeepSeek Harness 与 Node.js 指定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话批量生图：Agent 规划一组 Prompt，单次最多 10 张，失败单张自动重跑
- AI 画布：读取草图与圈选区域做局部重绘，擦除区外像素与原图逐字节一致
- 内置 500+ Prompt 灵感库与角色制作面板，Agent 自动检索套用
- 支持 10 类 Provider 与本地 ComfyUI 多工作流，订阅账号免 Key 生图

## 适用场景

- 给文章或笔记一次性配一整套统一风格的插图
- 在画布上圈出图片局部，用对话完成修改与迭代
- 用本地 ComfyUI 工作流在对话里跑私有化绘图
- 同一 Prompt 并发调用多个模型对比出图效果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L36: `dsh-image-gen` 是 DeepSeek Harness 的原生图像创作插件。它不是在对话框里塞一个生图按钮，而是让 **Agent 本身学会画图**：它能一次规划并生成一整组图，能看懂你在画布上的涂鸦和圈选，能自己去
> L40: 支持：Gemini · OpenAI / Compatible · Seedream · DashScope · Grok Imagine · GLM-Image · 本地 ComfyUI
> L96: 环境要求：DeepSeek Harness 稳定版本，Node.js `^22.19.0` 或 `>= 24.0.0`。

## 星数曲线

```mermaid
xychart-beta
    title "shanliuling/dsh-image-gen 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1747 --> 2278
    line [1791, 1882, 1914, 1911, 1943, 1965, 1996, 2013, 2032, 2062, 2098, 2105, 2082, 2096, 2109, 2108, 2126, 2161, 2173, 2171, 2179, 2186, 2192, 2208, 2220, 2225, 2234]
```

2026-11-28 1,791 → 2026-12-27 2,234（+443）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0285f391981d` · [字段定义](../../DATASET.md)*

# shanliuling/dsh-image-gen

⭐ 2,108 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/shanliuling/dsh-image-gen) · [官网](https://github.com/shanliuling/dsh-image-gen#readme) · 个人维护 · 中文 README

**DeepSeek Harness 的对话内图像生成插件**

以插件形式接入 DeepSeek Harness，让对话中的 Agent 具备图像生成能力：一句话批量生成（单次最多 10 张）、画布草图与圈选局部修改、角色一致性图生图、GIF 动图与 SVG 矢量输出。内置 500+ 提示词灵感库（本地缓存）、Studio 工作台参数调节、多模型并发对比与图库管理。支持 Gemini、OpenAI、Seedream、DashScope、Grok、GLM-Image 及本地 ComfyUI；ChatGPT/Grok/Google 订阅账号可登录免 API Key 使用。需 Node.js ^22.19.0 或 >=24.0.0，HTTPS 部署时无限画布需 tldraw License Key。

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

- 对话批量生图单次最多 10 张，单张失败自动重跑不影响其余
- AI 画布支持草图成图与圈选局部修改（圈外像素逐字节一致）
- 内置 500+ 提示词灵感库，Agent 自动检索并套用模板
- 支持本地 ComfyUI 多命名工作流与订阅账号免 Key 生图

## 适用场景

- 在 DSH 对话里为文章或笔记批量配一组风格统一的插图
- 上传参考图后让 Agent 做局部修改或保持角色换场景
- 用本地 ComfyUI 私有化工作流在对话中绘图
- 同一 Prompt 并发调用多个模型横向比较出图效果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L35: `dsh-image-gen` 是 DeepSeek Harness 的原生图像创作插件。它不是在对话框里塞一个生图按钮，而是让 **Agent 本身学会画图**：它能一次规划并生成一整组图，能看懂你在画布上的涂鸦和圈选，能自己去
> L39: 支持：Gemini · OpenAI / Compatible · Seedream · DashScope · Grok Imagine · GLM-Image · 本地 ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "shanliuling/dsh-image-gen 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1526 --> 2162
    line [1579, 1595, 1620, 1637, 1653, 1666, 1677, 1709, 1754, 1772, 1791, 1882, 1914, 1911, 1943, 1965, 1996, 2013, 2032, 2062, 2098, 2105, 2082, 2096, 2109, 2108]
```

2026-11-17 1,579 → 2026-12-16 2,108（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `ba5c8fe0c70e` · [字段定义](../../DATASET.md)*

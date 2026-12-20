# shanliuling/dsh-image-gen

⭐ 2,171 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/shanliuling/dsh-image-gen) · [官网](https://github.com/shanliuling/dsh-image-gen#readme) · 个人维护 · 中文 README

**DeepSeek Harness 用户：在对话内直接生成与编辑图像的插件**

dsh-image-gen 是 DeepSeek Harness 的图像生成插件，通过 pnpm 安装后在 DSH 对话中使用。Agent 可在对话中规划并批量生图（单次最多 10 张）、读取画布选区做草图转成图与局部修改、在 500+ Prompt 灵感库中检索模板，并提供 Studio 工作台、多模型并发对比、图库管理与 GIF 生成。图像产出依赖配置的外部 Provider（Gemini、OpenAI、Seedream、DashScope、Grok、GLM-Image 等）或本地 ComfyUI，订阅账号可免 API Key 登录生图；要求 Node.js ^22.19.0 或 >=24.0.0 及 DSH 稳定版本。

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

- 对话批量生图：Agent 拆解需求为多 Prompt，单次最多 10 张，单张失败不影响其余
- AI 画布：识别草图与圈选区域，支持草图转成图、擦除与局部重绘（圈外像素逐字节一致）
- 内置 500+ Prompt 灵感库与 awesome-gpt-image-2 案例集，本地缓存浏览不消耗额度
- 支持本地 ComfyUI 多命名工作流，占位符注入 prompt/seed/尺寸

## 适用场景

- 在对话中一句话为一组文章或笔记批量配图
- 上传草图或参考图，让 Agent 按圈选位置做局部修改
- 同一 Prompt 并发调用多个模型对比出图效果
- 接入本地 ComfyUI 工作流在私有环境生图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L35: `dsh-image-gen` 是 DeepSeek Harness 的原生图像创作插件。它不是在对话框里塞一个生图按钮，而是让 **Agent 本身学会画图**：它能一次规划并生成一整组图，能看懂你在画布上的涂鸦和圈选，能自己去
> L39: 支持：Gemini · OpenAI / Compatible · Seedream · DashScope · Grok Imagine · GLM-Image · 本地 ComfyUI

## 星数曲线

```mermaid
xychart-beta
    title "shanliuling/dsh-image-gen 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1601 --> 2225
    line [1653, 1666, 1677, 1709, 1754, 1772, 1791, 1882, 1914, 1911, 1943, 1965, 1996, 2013, 2032, 2062, 2098, 2105, 2082, 2096, 2109, 2108, 2126, 2161, 2173, 2171]
```

2026-11-21 1,653 → 2026-12-20 2,171（+518）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `343f049d1714` · [字段定义](../../DATASET.md)*

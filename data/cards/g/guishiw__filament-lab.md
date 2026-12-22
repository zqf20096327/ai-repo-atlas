# guishiw/filament-lab

⭐ 13 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/guishiw/filament-lab) · [官网](https://guishiw.github.io/filament-lab/) · 个人维护 · 中文 README

**网页端 3D 织物物理实验室，带多模型 AI 造型师**

纯前端 3D 织物物理实验室：Three.js 渲染、自定义 GLSL 着色器（GGX 皮肤、各向异性丝袜、百褶裙）、90Hz 弹簧网格与 PBD 布料模拟、Web Audio 合成音效。支持自定义人物体型肤色、本地上传贴图/背景与染色。AI 部分为造型师面板：自然语言生成搭配参数、识图复刻穿搭、生成无缝 SVG 织物纹样，兼容多家服务商与本地 Ollama，未配置 Key 时可走内置离线引擎。通过 npm 启动开发服务器在浏览器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言搭配生成：自动应用体型、肤色、材质、丹尼数、灯光与氛围参数
- 参考图识图复刻：多模态模型解析色系质感并映射到 3D 舞台
- 大模型生成无缝 SVG 织物纹样，经安全清洗后光栅化为贴图
- 多服务商兼容与零 Key 离线模式（离线智能搭配与 SVG 纹样引擎）

## 适用场景

- 在浏览器中实时调参演示布料物理与着色效果
- 用中文描述生成人物穿搭方案并应用到 3D 人台
- 上传穿搭参考图让 AI 复刻到 3D 舞台
- 为丝袜/裙装生成无缝织物纹样贴图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 基于 Three.js + 自定义 GLSL 着色器 + Canvas 2D 程序化纹理 + Web Audio 合成的纯前端 3D 织物物理实验室，支持**自定义人物体型/肤质、自定义图片贴图/背景上传，以及多模型 AI 造型师（
> L20:  - **多服务商与零 Key 离线模式**：兼容 **OpenAI / DeepSeek / OpenRouter / Google Gemini / 本地 Ollama**（API Key 仅保存在浏览器 `localStor

## 星数曲线

```mermaid
xychart-beta
    title "guishiw/filament-lab 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 14
    line [3, 4, 6, 9, 10, 13]
```

2026-12-13 3 → 2026-12-22 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ba94fdb5f0fb` · [字段定义](../../DATASET.md)*

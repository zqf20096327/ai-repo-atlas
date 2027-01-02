# luern0313/Nibelle-Studio

⭐ 109 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/luern0313/Nibelle-Studio) · 个人维护 · 中文 README

**为 AI 设计的矢量绘画引擎：AI 生成分层矢量插画**

Nibelle 提供一套面向 AI 的矢量绘画工具链：AI 按 Skill 指引调用 Rust CLI 生成 .nibl 画稿，用户在基于 WASM/WebGPU 的 Studio（浏览器）中查看、点选笔迹、开关 Shader 并导出 PNG。画稿格式为 ZIP 包，入口 scene.svg 用 SVG 扩展记录画笔、笔压和 Shader 引用。支持文字起稿、按参考图临摹、局部渲染与偏移诊断。渲染需要硬件 GPU；Skill 内置 CLI 无需安装 Python 或 Rust，从源码构建则需 Rust 工具链与 Python 3.11+。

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

- .nibl 画稿保留图层、路径、画笔参数与 Shader，可逐笔被 AI 单独修改
- SVG 扩展记录笔压曲线（如 nib:pressure）控制线条粗细与着墨
- WGSL Shader 提供纹理、材质、滤镜，支持 AI 自行编写
- CLI 提供 render/inspect/compare/diagnose 等命令，支持按笔迹 ID 对照原图检查偏差

## 适用场景

- 让 AI 从文字描述生成分层矢量插画并输出 .nibl 画稿
- 临摹参考插画，AI 逐处检查和修正偏差
- 在 Studio 中查看画稿、调整图层或开关 Shader 后导出 PNG

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L13:  为 AI 设计的矢量绘画引擎
> L83: Windows x64、macOS（x64、ARM64）和 Linux（x64、ARM64，glibc 2.28 及以上）共用一个 Nibelle Skill 安装包。内置的 Rust CLI 在本机渲染画稿和分析图像，无需安装 
> L105: AI 按 Skill 指引调用 CLI 生成 .nibl 画稿，用户在 Studio 查看画稿并反馈。两端共用 Nibelle Engine

## 星数曲线

```mermaid
xychart-beta
    title "luern0313/Nibelle-Studio 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 17 --> 114
    line [25, 45, 67, 75, 84, 88, 91, 102, 104, 106, 106]
```

2026-12-21 25 → 2027-01-02 106（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `10baa9105b6f` · [字段定义](../../DATASET.md)*

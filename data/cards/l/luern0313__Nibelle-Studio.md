# luern0313/Nibelle-Studio

⭐ 106 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/luern0313/Nibelle-Studio) · 个人维护 · 中文 README

**为 AI 设计的矢量绘画引擎与画稿格式**

Nibelle 在 SVG 基础上扩展画笔（笔压曲线）与 WGSL Shader，形成保留图层、路径、画笔参数和滤镜的 .nibl 画稿格式。引擎基于 Rust 与 wgpu，由 WebGPU 网页端 Studio 与本机 CLI 组成；AI 编程助手通过 Skill 包调用 CLI 完成渲染、图像分析、临摹比对（compare/diagnose）与打包。渲染需硬件 GPU，源码构建需 Rust 工具链与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SVG 基础上加入画笔与 Shader，画稿逐笔可解释、可编辑
- CLI 提供 render/inspect/compare/diagnose 等命令供 AI 调用
- WebGPU 网页版 Studio 可离线打开，无需部署服务
- 跨 Windows/macOS/Linux 五平台的 Skill 安装包

## 适用场景

- 让 AI 编程助手从文字描述生成分层矢量插画
- 对照参考图逐处临摹并检查偏差
- 在 Studio 中查看画稿、调整图层并导出 PNG

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10:  为 AI 设计的矢量绘画引擎
> L58: 用 `$nibelle` 可以从文字开始画，也可以继续修改已有画稿。**临摹插画**时，AI 会按原尺寸对照参考图，逐处检查和修正偏差。
> L95: Nibelle Studio 和 Nibelle CLI 共用 Nibelle Engine。引擎基于 Rust 和 wgpu，绘制画稿需要硬件 GPU。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a819c75b8190` · [字段定义](../../DATASET.md)*

# luern0313/Nibelle-Studio

⭐ 104 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/luern0313/Nibelle-Studio) · 个人维护 · 中文 README

**为 AI 设计的矢量绘画引擎，让 AI 生成可编辑画稿**

在 SVG 基础上加入画笔（笔压、断墨）与 WGSL Shader 的矢量绘画引擎，`.nibl` 画稿保留图层、路径、画笔参数和 Shader，每一笔可解释、可编辑。提供 Web 版 Studio（WebGPU 浏览器渲染）与 Rust CLI（渲染、检查改动、测量偏移、打包画稿）。通过 Skill 包供 AI 编程助手加载，用 `$nibelle` 从文字画图或按参考图临摹；渲染需硬件 GPU，CLI 无需安装 Python 或 Rust。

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

- SVG 基础上扩展画笔与 Shader，画稿保留图层与笔迹参数
- Rust CLI 支持 render/inspect/compare/diagnose/pack 等操作
- 跨平台 Skill 包（Windows/macOS/Linux），内置 CLI 无需 Python 或 Rust
- 可按参考图临摹并逐处检查偏差

## 适用场景

- 用 AI 从文字描述生成分层插画
- 对照原图让 AI 临摹并修正细节
- 在 Studio 中查看画稿、调整图层并导出 PNG

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10:  为 AI 设计的矢量绘画引擎
> L79: 下载 Skill 并解压，得到一个 `nibelle/` 文件夹。选用能看图、读写文件和执行命令的 AI 编程助手，按它的 Skill 安装说明加载整个文件夹。试着这样说。

## 星数曲线

```mermaid
xychart-beta
    title "luern0313/Nibelle-Studio 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 111
    line [25, 45, 67, 75, 84, 88, 91, 102, 104]
```

2026-12-21 25 → 2026-12-31 104（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `ca765b277d51` · [字段定义](../../DATASET.md)*

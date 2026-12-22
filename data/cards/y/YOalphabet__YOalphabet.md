# YOalphabet/YOalphabet

⭐ 23 · HTML · MIT · 推送 2026-12-21 · [GitHub](https://github.com/YOalphabet/YOalphabet) · [官网](https://yoalphabet.github.io/YOalphabet/) · 个人维护

**由 4-bit 数值规则生成的 16 字形几何文字系统与规范**

YOalphabet 是一套确定性生成的书写系统：每个字形由 4-bit 编码经布尔公式计算出外轮廓与内部对角线，无需查找表或字体资产；每个字形同时对应二进制码、十进制数、几何形状与一个 IPA 音素。核心 16 字形被锁定不变，另提供 26 字母英语适配、规范/旋转两种几何剖面、多种风格开源字体（MIT 许可），并附在线转换器（浏览器离线可用）与点击游戏。README 明确说明它不是语言，也不做识别或解析。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字形由 4-bit 编码与布尔公式确定性生成，零查找表、无内嵌字体资产
- 一字形对应二进制码、十进制数、几何形状与 IPA 音素的四重映射
- 核心 16 字形规范锁定，引用形状可由算法重建
- 提供在线转换器（离线可用、可存 .jpg）、点击游戏与多种风格字体

## 适用场景

- 在点阵屏、微控制器等资源受限设备上以极低开销渲染字形
- 为标识符、显示器编码提供可视化二进制表示
- 作为人工文字（neography）学习、书写与实验
- 以 16 个跨语言可用 IPA 音素为基础做音译书写

## 场景标签

 · 领域:设计/文字系统

## 证据(README 行号)

> L14: YOalphabet is a script of 16 core glyphs. Each glyph lives in a square, and the four edges of that square are four 
> L42: YOalphabet is a deterministic writing system generated from a 4-bit code.
> L100: > **Engineering Advantage:** YOalphabet is not a static icon set, but a pure procedural algorithm. The geometry of

## 星数曲线

```mermaid
xychart-beta
    title "YOalphabet/YOalphabet 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `28a75df5eb15` · [字段定义](../../DATASET.md)*

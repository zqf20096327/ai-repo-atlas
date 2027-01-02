# openai/textgrain

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/openai/textgrain) · 个人维护

**语言模型文本水印的熵校准算法参考实现**

论文「textGrain: Entropy-Calibrated Watermarking for Language Model Text」的 Python 参考实现，提供在水印嵌入与检测功能，通过示例 key 对 token 序列嵌入水印并检测。依赖 Python 3.10+ 与 blake3，使用 uv 运行脚本与自测。README 未给出论文链接、API 文档或安装为库的说明，仅以单脚本形式提供演示与自检入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供水印嵌入与检测功能（--demo 示例）
- 提供自测命令（--self-test）
- 依赖 blake3 哈希库，由 uv 自动安装

## 适用场景

- 复现论文中的水印算法行为
- 在自己的 token 序列上试用文本水印嵌入与检测

## 场景标签

 · 领域:LLM/内容溯源与水印

## 证据(README 行号)

> L3: Python reference implementation of textGrain.
> L9: Embed and detect a watermark in a toy token sequence using an example key:

## 星数曲线

```mermaid
xychart-beta
    title "openai/textgrain 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 61
    line [36, 51, 53, 52, 54, 55, 56, 57, 56, 58, 59, 59]
```

2026-12-10 36 → 2027-01-02 59（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `0342f83d8de8` · [字段定义](../../DATASET.md)*

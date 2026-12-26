# matthewdeanmartin/whats_that_code

⭐ 26 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/matthewdeanmartin/whats_that_code) · [官网](https://matthewdeanmartin.github.io/whats_that_code/) · 个人维护

**纯 Python 源代码编程语言检测库**

Python 编程语言检测库：对源代码用分类器集合（文件扩展名、shebang、关键词、正则模式计数、解析器、标签）逐一判定，再用投票算法综合结果，输出单一语言名或 None。定位为快速初判的兜底方案，适合扩展名/标签已无法分类的代码。正则热路径默认用 re2 加速并在缺 wheel 时回退 stdlib re；可选开启解析器证据提升准确率；可配置抑制低置信的冷门语言猜测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多信号集成判定：扩展名、shebang、关键词、正则计数、解析、标签，投票算法综合
- 纯 Python，无机器学习依赖；re2 加速正则路径，缺 wheel 时自动回退 stdlib re
- 可选 use_parsers 选项：stdlib 解析器加约 26 个 tree-sitter 语法提升准确率
- 支持 Python 3.10–3.14；准确率报告随文档发布

## 适用场景

- 对无扩展名或扩展名不可靠的源码片段做语言初判
- 代码抽取/爬取工具中作为语言识别的兜底分类步骤
- 需要无 ML 依赖、纯 Python 环境的语言检测

## 场景标签

 · 领域:开发者工具/源码分析

## 证据(README 行号)

> L5: It detects the programming language of source code with an ensemble of classifiers.
> L11: - a Python programming language detector

## 星数曲线

```mermaid
xychart-beta
    title "matthewdeanmartin/whats_that_code 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `008ffd6589fc` · [字段定义](../../DATASET.md)*

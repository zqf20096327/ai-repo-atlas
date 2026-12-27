# matthewdeanmartin/whats_that_code

⭐ 26 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/matthewdeanmartin/whats_that_code) · [官网](https://matthewdeanmartin.github.io/whats_that_code/) · 个人维护

**纯 Python 库：从源码片段集成多分类器检测编程语言**

Python 编写的编程语言检测库，通过多分类器集成（投票算法）输出源码语言名。检测路径依次检查文件扩展名、shebang、关键字、正则模式计数、尝试解析（Python/JSON/XML/TOML 及约 26 个 tree-sitter 语法）和标签，分类器对各项结果投票合并。正则热点路径默认使用 Google 的 re2（无 wheel 时回退 stdlib re），可选项 use_parsers 开启真实解析提升代码-only 准确率。作者声明无机器学习依赖，适用场景为快速初步判断；准确率依赖可用提示，报告存于 docs/accuracy.md。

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

- 多分类器集成投票：扩展名/shebang/关键字/正则/解析/标签六路证据
- 可选 use_parsers 选项启用约 26 个 tree-sitter 语法解析
- 默认依赖 re2 实现线性时间匹配，无 wheel 平台回退 stdlib re
- 声明无机器学习依赖，Python 3.10–3.14 测试

## 适用场景

- 对无法通过扩展名或标签分类的代码片段做兜底语言识别
- 在代码提取工具中快速获得语言初步判断
- 在不含机器学习依赖的环境中做源码语言检测

## 场景标签

 · 领域:开发工具/源码分析

## 证据(README 行号)

> L3: This is a Python programming language detection library. See the homepage for a quick introduction and the documenta
> L5: It detects the programming language of source code with an ensemble of classifiers.
> L11: - a Python programming language detector

## 星数曲线

```mermaid
xychart-beta
    title "matthewdeanmartin/whats_that_code 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-27"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-28 25 → 2026-12-27 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ef93a9f209f5` · [字段定义](../../DATASET.md)*

# BramVanroy/spacy-conll

⭐ 81 · Python · BSD-2-Clause · 推送 2026-12-09 · [GitHub](https://github.com/BramVanroy/spacy-conll) · [官网](https://bramvanroy.github.io/spacy-conll/) · 个人维护

**spaCy 管道组件：解析结果与 CoNLL-U 格式互转**

作为 spaCy 管道组件，将解析后的文档格式化为 CoNLL-U，并把 CoNLL-U 读入 spaCy Doc 对象，同时提供命令行工具 parse-as-conll。支持 spaCy 模型，可选 UDPipe 后端以输出 Universal Dependencies 标签；spacy-stanza 因长期无维护已不再支持。通过 pip 安装，需要 Python 3.11+ 并另装 spaCy 模型，BSD 2-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 spaCy 解析结果格式化为 CoNLL-U，并支持 CoNLL-U 读入 Doc
- 命令行工具 parse-as-conll 可直接解析输出
- 可选 UDPipe 后端，输出 Universal Dependencies 标签
- 提供 usage/API/迁移文档与可运行示例脚本

## 适用场景

- 把 spaCy 解析结果转成 CoNLL-U 供下游工具读取
- 将 CoNLL-U 语料读入 spaCy Doc 做进一步处理
- 通过命令行批量解析文本并输出 CoNLL-U 格式

## 场景标签

 · 领域:自然语言处理/工具库

## 证据(README 行号)

> L8: spacy-conll is a spaCy pipeline component that formats parsed documents as CoNLL-U. It also reads CoNLL-U into spaCy
> L10: The output labels are those of the model that you use. For Universal Dependencies labels, use the UDPipe backend. `

## 星数曲线

```mermaid
xychart-beta
    title "BramVanroy/spacy-conll 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-21"]
    y-axis "stars" 80 --> 83
    line [82, 81, 81]
```

2026-12-10 82 → 2026-12-21 81（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6dc2b1db002d` · [字段定义](../../DATASET.md)*

# Yasas-Sri/MethodGraph

⭐ 7 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Yasas-Sri/MethodGraph) · 个人维护

**把 ML 论文方法转成可点击溯源的交互式方法图的本地桌面应用**

面向需要理解、实现或复现机器学习论文的读者：导入 PDF 后解析并抽取层级化方法图，每个节点、边、超参数与符号都链接到论文中经校验的原文引句，点击图元素即跳转到 PDF 对应段落。抽取结果带 explicit/inferred 标记与低置信度审查队列，支持手动绘图模式、撤销/重做与 JSON/Mermaid/Graphviz 导出。当前为 alpha（0.1.0），仅能从源码构建，仅在 Linux 上验证过，无安装包，仅支持文本型 PDF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 方法图每个元素链接到 PDF 中经匹配校验的引句，未验证引句降级为 inferred
- 支持本地模型（llama.cpp、Ollama）、OpenAI 兼容端点、Anthropic API 及无模型的手动模式
- 复现清单（found/partial/not found）可复制为 Markdown，导出支持训练/推理过滤
- API key 仅存环境变量名，不落盘

## 适用场景

- 读论文时快速定位方法细节在原文中的出处
- 整理复现所需步骤清单并检查缺失细节
- 手动绘制论文方法图并附引句做笔记

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: MethodGraph is a local-first desktop app for people who need to understand, implement or reproduce machine-learning 
> L27: The model never gets the last word. Every quote it returns is matched against the parsed text of the paper, exactly

## 星数曲线

```mermaid
xychart-beta
    title "Yasas-Sri/MethodGraph 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-21 7 → 2026-12-26 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ca750d01e49e` · [字段定义](../../DATASET.md)*

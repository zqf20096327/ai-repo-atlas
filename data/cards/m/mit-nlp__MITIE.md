# mit-nlp/MITIE

⭐ 2,959 · C++ · 推送 2026-12-17 · [GitHub](https://github.com/mit-nlp/MITIE) · 组织维护

**免费商用（含商业用途）的命名实体识别与关系检测 C++ 库**

MITIE 是一个信息抽取库与工具集，提供命名实体抽取、二元关系检测，以及训练自定义抽取器/关系检测器的工具。核心用 C++ 编写，构建于 dlib 之上，使用分布式词嵌入与结构化 SVM 技术；提供英语、西班牙语、德语预训练模型（基于 CoNLL 2003、ACE、Wikipedia 等语料训练）。主 API 为 C API，并附 Python、Java、R、C、C++、MATLAB 绑定；运行示例前需下载模型文件，库本体需经 make 或 CMake 编译，另有 Python 2.7 与 64 位 Java 预编译包下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 命名实体抽取与二元关系检测工具，可训练自定义模型
- 英语/西班牙语/德语预训练模型
- C API 为主，附 Python/Java/R/C/C++/MATLAB 绑定，社区另有 OCaml/.NET/PHP/Ruby 绑定
- 命令行流式 NER 工具，可逐行处理文本并输出标注结果

## 适用场景

- 从文本中抽取人名、地点等命名实体
- 训练领域自定义的实体识别或关系抽取模型
- 在 C++/Python/Java 等应用中集成信息抽取功能

## 场景标签

 · 领域:自然语言处理/信息抽取

## 证据(README 行号)

> L4: state-of-the-art information extraction
> L5: tools. The current release includes tools for performing [named entity
> L10: MITIE is built on top of dlib, a high-performance machine-learning library[1], MITIE makes use of several state-of-

## 星数曲线

```mermaid
xychart-beta
    title "mit-nlp/MITIE 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2958 --> 2960
    line [2959, 2959]
```

2026-12-19 2,959 → 2026-12-20 2,959（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `df3cbdb193dc` · [字段定义](../../DATASET.md)*

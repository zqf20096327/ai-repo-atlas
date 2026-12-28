# Xenios91/Glyph

⭐ 18 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Xenios91/Glyph) · 个人维护

**面向安全研究者的跨架构 ELF 二进制分析工具**

Glyph 用 Ghidra 反编译 32/64 位 ELF 二进制，并用机器学习与 NLP 技术做跨架构函数指纹识别。功能包括基于 scikit-learn 的模型训练与函数分类预测、按 CWE 目录的危险函数扫描（可选 LLM 辅助分析、输出结构化 VERDICT）、二进制相似度比较、代码复用检测、调用图可视化与二进制库管理。通过 Web UI 与 JWT/API key 认证的 REST API 提供服务，长任务后台执行。运行需 Python 3.11+ 与 Ghidra 12.0+，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨架构函数指纹识别（ML/NLP，scikit-learn 分类器）
- 危险函数扫描与基于调用图的污点分析，可选 LLM 辅助判定
- 二进制相似度评分与代码复用检测
- Web UI + REST API（JWT/API key），LLM API key 静态加密存储

## 适用场景

- 对 IoT 设固件做跨架构函数识别与逆向分析
- 扫描二进制中的危险 API 用法并评估可利用性
- 比对多个样本发现恶意软件家族与重打包样本
- 通过调用图可视化理解函数间关系

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Glyph decompiles 32- and 64-bit ELF binaries with Ghidra and applies machine learning and natural language processin
> L7: - **Model training & prediction** — train scikit-learn classifiers on known binaries, then use them to identify and 

## 星数曲线

```mermaid
xychart-beta
    title "Xenios91/Glyph 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-29 17 → 2026-12-28 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `0980c97c206e` · [字段定义](../../DATASET.md)*

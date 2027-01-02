# FlacSy/BadWords

⭐ 25 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FlacSy/BadWords) · [官网](https://badwords.flacsy.dev) · 个人维护

**给内容审核场景提供多语言脏话过滤与毒性评分的库**

以 Rust 为核心的多语言亵渎过滤引擎，通过 PyO3 提供 Python 绑定、通过 WebAssembly 提供 JavaScript/TypeScript 绑定，Rust 项目可直接依赖核心 crate。先做文本规范化（NFKC、大小写折叠、同形字、西里尔/拉丁转写）再在 26 种语言、20356 条词典中查找，支持可选的模糊、短语与子串匹配及混淆规避检测。附带可选的 XLM-RoBERTa INT8 ONNX 毒性模型，输出 7 个维度的多标签概率，并提供 HybridFilter 将规则与模型串联。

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

- Rust 引擎 + PyO3/WASM 双绑定，批量调用释放 GIL
- 26 种语言 20356 条词典与规范化规避检测（混淆字、变体拼写）
- 可选 XLM-RoBERTa INT8 ONNX 模型输出 7 维毒性概率，无需 torch
- 规则与模型组合的 HybridFilter 与各检测器的误报率/基准数据

## 适用场景

- 用户生成内容发布前过滤脏话并自动打码
- 评论/弹幕系统做多维度毒性评分（侮辱、威胁、身份攻击等）
- 按语言加载词典并自定义敏感词与白名单

## 场景标签

 · 领域:内容审核/NLP

## 证据(README 行号)

> L3: **High-performance profanity filter for Python, Rust, and JavaScript (WebAssembly)
> L214: The optional model is XLM-RoBERTa, INT8-quantized, run through ONNX Runtime —
> L242: The rules answer "is this word in the dictionary". The model answers "how

## 星数曲线

```mermaid
xychart-beta
    title "FlacSy/BadWords 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-03 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `59f37d900136` · [字段定义](../../DATASET.md)*

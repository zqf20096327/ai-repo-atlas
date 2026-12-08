# bretttolbert/verbecc

⭐ 107 · Python · LGPL-3.0 · 推送 2026-11-08 · [GitHub](https://github.com/bretttolbert/verbecc) · [官网](http://verbe.cc) · 个人维护

**六种罗曼语动词变位 Python 库，支持未知动词的 ML 预测**

提供加泰罗尼亚语、西班牙语、法语、意大利语、葡萄牙语和罗马尼亚语的动词完整变位：已知动词基于 XML 变位模板做字符串变换，未知动词用机器学习（scikit-learn）预测变位模板，自称准确率 99%。覆盖简单与复合时态、地区变体（如加泰罗尼亚语 vs 瓦伦西亚语）、性数与代词屈折。2.x 版本全类型标注并返回包装对象，带 to_json/to_yaml。以 pip 包发布，另提供 Web GUI 与 HTTP API 演示，CI 测试 Python 3.10–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持六种罗曼语动词完整变位（简单+复合时态）
- 未知动词用机器学习预测变位模板，已知动词无需 ML
- 包含地区变体与全部性/数/代词屈折（含 voseo、usted/on）
- 全类型标注的 Python 库，返回对象支持 to_json/to_yaml

## 适用场景

- 为 NLP 管线生成六种罗曼语动词的全部变位形式
- 查询词典外新词/派生词的动词变位
- 语言学研究与教学中批量生成变位表（含地区变体）

## 场景标签

 · 领域:自然语言处理/语言学工具

## 证据(README 行号)

> L3: # Python library for verb conjugation in French, Spanish, Catalan, Italian, Portuguese, and Romanian, enhanced by ma
> L37:  * Predict conjugation of unknown verbs with 99% accuracy using machine learning techniques
> L52:  * Dependencies: `scikit-learn`, `scipy`, `numpy`, `lxml`, `pyaml`, `jsbeautifier`, `importlib_resources`

## 星数曲线

```mermaid
xychart-beta
    title "bretttolbert/verbecc 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-23", "2026-12-08"]
    y-axis "stars" 105 --> 108
    line [107, 106, 107, 107]
```

2026-11-08 107 → 2026-12-08 107（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `6ce12740ea37` · [字段定义](../../DATASET.md)*

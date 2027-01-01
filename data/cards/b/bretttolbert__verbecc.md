# bretttolbert/verbecc

⭐ 109 · Python · LGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/bretttolbert/verbecc) · [官网](http://verbe.cc) · 个人维护

**支持6种罗曼语动词变位的Python库，ML预测未知动词变位**

verbecc 是一个 Python 库，对法语、西班牙语、加泰罗尼亚语、意大利语、葡萄牙语和罗马尼亚语动词做完整变位。已知动词基于 XML 变位模板的字符串变换生成变位表；未知动词用机器学习模型预测变位模板。输出包含简单与复合时态、性别屈折、地区变体（如加泰罗尼亚语/瓦伦西亚语）与西班牙语 voseo。提供 Web GUI 与 HTTP API 在线演示，支持 Python 3.10–3.14，在学术出版物中被引用。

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

- 6 种罗曼语动词的完整变位（简单+复合时态、性别屈折）
- 未知动词经机器学习预测变位模板，并返回 pred_score
- Web GUI 与 HTTP API 在线演示
- Python 3.10–3.14，经 GitHub Actions CI 测试

## 适用场景

- 查询某罗曼语动词在任意时态人称下的完整变位
- 为不认识的动词预测变位模板
- 在 NLP 或语言学应用中通过 HTTP API 获取变位结果

## 场景标签

 · 领域:自然语言处理/语言学工具

## 证据(README 行号)

> L3: # Python library for verb conjugation in French, Spanish, Catalan, Italian, Portuguese, and Romanian, enhanced by ma
> L60:  * Predict conjugation of unknown verbs with 99% accuracy using machine learning techniques

## 星数曲线

```mermaid
xychart-beta
    title "bretttolbert/verbecc 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-27", "2027-01-01"]
    y-axis "stars" 106 --> 110
    line [107, 108, 109, 109]
```

2026-12-02 107 → 2027-01-01 109（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4e9db6a03d9d` · [字段定义](../../DATASET.md)*

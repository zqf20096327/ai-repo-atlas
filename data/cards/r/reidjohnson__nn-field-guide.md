# reidjohnson/nn-field-guide

⭐ 24 · Python · CC-BY-SA-4.0 · 推送 2026-10-31 · [GitHub](https://github.com/reidjohnson/nn-field-guide) · [官网](https://reidjohnson.github.io/nn-field-guide/) · 个人维护

**神经网络架构参考图表：从感知机到扩散 LLM 的海报与交互页**

以统一规范（architectures.yaml）驱动的神经网络架构与训练方案参考图，覆盖 1958 年感知机至 2025 年扩散 LLM，输出 PDF 海报与交互式网页。每个单元以颜色和符号双重编码表示角色（输入/隐藏/状态/混合/输出等），兼容色盲读者；网页含术语表、分步图解与阅读路径。全部图形由 guide.py 从同一 YAML 生成，带 lint 校验与 Playwright 浏览器测试，发布到 GitHub Pages。需 Python 3.10+，精确 PDF/PNG 输出需指定字体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 YAML 规范生成面板、海报与网页，保证三者一致
- 颜色+符号双重编码，无色与色盲读者均可阅读
- 带 lint 校验图形与元数据，Playwright 驱动 Chromium 做浏览器测试
- 支持通过 YAML 条目新增架构与术语表条目

## 适用场景

- 学习和查阅神经网络架构的演进脉络
- 教学中展示注意力、卷积、门控等机制的图解
- 为讲解或文章获取架构示意图海报

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: A reference chart of neural network architectures and training schemes, from the perceptron (1958) to diffusion LLMs
> L35: Everything is drawn by `guide.py` from `architectures.yaml`, so the panels, the poster, and the page always match; 

## 星数曲线

```mermaid
xychart-beta
    title "reidjohnson/nn-field-guide 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-12-03 23 → 2027-01-02 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `43c5a08f7b0c` · [字段定义](../../DATASET.md)*

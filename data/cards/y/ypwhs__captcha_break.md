# ypwhs/captcha_break

⭐ 2,823 · Jupyter Notebook · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ypwhs/captcha_break) · 个人维护 · 中文 README

**深度学习破解 captcha 验证码的教程代码**

以 Jupyter Notebook 形式提供的验证码识别教程：用 captcha 库生成数字+大写字母验证码，先以 Keras 搭建 VGG 风格 CNN 做多分类器识别（98.26%），再引入 CTC Loss 与双向 GRU 做序列建模（99.21%），另附 PyTorch 版 notebook（99.57%）。涵盖数据生成器（Sequence 类）、模型可视化、回调、评估等完整训练流程。训练建议使用 NVIDIA 显卡（CuDNNGRU），CPU 下需改用普通 GRU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CNN 多分类器与 CNN+CTC+GRU 两套识别方案及完整训练代码
- 基于 Keras Sequence 的多进程数据生成器
- 提供 PyTorch 版 CTC 实现 notebook
- 模型总体准确率 98.26% / 99.21%（作者自述）

## 适用场景

- 学习用 Keras/PyTorch 训练验证码识别模型
- 了解 CTC Loss 在序列识别中的应用
- 复用其数据生成器与评估回调代码

## 场景标签

`教程课程` `OCR` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L1: # 使用深度学习来破解 captcha 验证码
> L3: 本项目会通过 Keras 搭建一个深度卷积神经网络来识别 captcha 验证码，建议使用显卡来运行该项目。
> L5: 下面的可视化代码都是在 `jupyter notebook` 中完成的，如果你希望写成 python 脚本，稍加修改即可正常运行，当然也可以去掉这些可视化代码。

## 星数曲线

```mermaid
xychart-beta
    title "ypwhs/captcha_break 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2817 --> 2824
    line [2818, 2819, 2820, 2821, 2822, 2821, 2823, 2823]
```

2026-12-10 2,818 → 2027-01-02 2,823（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `fba8fc91730d` · [字段定义](../../DATASET.md)*

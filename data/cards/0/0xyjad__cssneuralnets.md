# 0xyjad/cssneuralnets

⭐ 5 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/0xyjad/cssneuralnets) · [官网](https://0xyjad.github.io/cssneuralnets/) · 个人维护

**把 PyTorch 神经网络编译成纯 CSS 的实验编译器**

项目将训练好的小型稠密神经网络（Linear+ReLU）编译为纯 CSS 样式表：加权求和、ReLU 激活、logit 计算与类别选择全部由浏览器 CSS 引擎完成，MNIST 测试集分类准确率 97.52%，无 JavaScript 推理、无 WebAssembly/WebGPU。仓库提供已编译的三个模型样式表（原始版与两个蒸馏/增广压缩版）、绘图演示与免 JS 的 MNIST 工作表，附 Python 编译器包（pip 安装）导出自有模型；跨 Chrome/Firefox/WebKit 三引擎用 Playwright 验证输出一致。限制：仅覆盖小规模固定尺寸稠密网络，卷积与动态图不在测试范围。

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

- 纯 CSS 推理：MNIST 准确率 97.52%，无 JavaScript/WebAssembly/WebGPU
- 提供 Python 编译器导出 PyTorch Linear/ReLU/Sequential 模型为样式表
- 三种压缩模型（最小 Brotli 8,620 B）与三浏览器引擎一致性验证
- 基于注册数值自定义属性与 CSS 数学函数实现部分和与 argmax 选择

## 适用场景

- 在浏览器里演示无 JS 的手写数字分类
- 把小型 PyTorch 模型导出为 CSS 样式表嵌入页面
- 复现 CSS 引擎推理的性能与跨浏览器基准实验

## 场景标签

 · 领域:机器学习/浏览器技术实验

## 证据(README 行号)

> L3: I compiled a neural network into CSS.
> L5: The resulting stylesheet correctly classified 9,752 of 10,000 handwritten digits from the official MNIST test set. E
> L78: Install from the repository root with `python -m pip install .` in a Python environment. This example writes a stan

## 星数曲线

```mermaid
xychart-beta
    title "0xyjad/cssneuralnets 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bf023b1ea99b` · [字段定义](../../DATASET.md)*

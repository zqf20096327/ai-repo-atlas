# chunsj/TH

⭐ 61 · Common Lisp · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/chunsj/TH) · [官网](https://bitbucket.org/chunsj/th/) · 个人维护

**Common Lisp 深度学习库：张量运算与自动反向传播**

基于 libTH/libTHNN 的 Common Lisp 深度学习库，支持自动反向传播，API 采用数学风格运算符（$+、$@、$sigmoid 等）而非层抽象，并提供 th.layers 简化构造。运行在 SBCL 与 Clozure CL 上（SBCL 性能更好），依赖自建 libTHTensor/libTHNeural 动态库与 mu 工具库，通过 quicklisp 加载。当前不支持 CUDA；因外部内存管理 GC 不感知，需手动插入 full gc，默认上限 4GB。作者定位为个人学习深度学习的项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 支持自动反向传播的 Common Lisp 张量/神经网络库
- 提供数学风格运算符 API 与 th.layers 层 API 两种方式
- 支持 VGG16/19、ResNet、DenseNet、SqueezeNet 预训练模型加载
- 含 RNN/LSTM、GAN、DQN、MCMC/MH、变分推断等示例

## 适用场景

- 在 Common Lisp 环境中训练神经网络
- 学习自动反向传播与深度学习原理
- 加载 PyTorch 生成的权重运行预训练模型
- 进行 MCMC 与变分推断实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L1: # My Deep Learning Library for Common Lisp using libTH/libTHNN
> L20:  Common Lisp Deep Learning Library which supports automatic backpropagation. I'd like to learn how
> L63:  5. Cats and Dogs CNN: 5

## 星数曲线

```mermaid
xychart-beta
    title "chunsj/TH 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-31", "2027-01-02"]
    y-axis "stars" 59 --> 62
    line [60, 61, 61]
```

2026-12-06 60 → 2027-01-02 61（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e277434cda37` · [字段定义](../../DATASET.md)*

# codeplea/genann

⭐ 2,308 · C · Zlib · 推送 2026-12-30 · [GitHub](https://github.com/codeplea/genann) · [官网](https://codeplea.com/genann) · 个人维护

**C99 单文件前馈神经网络库：训练与预测**

用 C99 编写的前馈人工神经网络库，仅由 genann.c 与 genann.h 两个文件构成，无外部依赖。提供网络创建/复制/释放、反向传播训练、文本格式的保存与读取，以及前向推理输出预测结果。权重集中存放在连续内存块中，可直接配合爬山法、遗传算法、模拟退火等直接搜索优化方法训练。支持 sigmoid/tanh/ReLU/linear/threshold 激活函数替换；genann_run() 非线程安全，多线程需使用 genann_run_r() 并传入各线程独立的 scratch 数组。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | Zlib |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单源文件+头文件，无依赖，加入项目即可使用
- 提供反向传播训练，兼容遗传算法等直接搜索训练方式
- 支持读取/保存文本格式网络，及 5 种可替换激活函数
- genann_run_r() 提供带 scratch 数组的多线程推理接口

## 适用场景

- 在 C/C++ 项目中嵌入小型神经网络做预测
- 教学或实验中演示反向传播与 XOR/IRIS 等经典任务
- 用遗传算法等优化方法直接搜索网络权重

## 场景标签

 · 领域:机器学习/基础库

## 证据(README 行号)

> L8: Genann is a minimal, well-tested library for training and using feedforward
> L116: Call `genann_run()` on a trained ANN to run a feed-forward pass on a given set of inputs. `genann_run()`

## 星数曲线

```mermaid
xychart-beta
    title "codeplea/genann 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2303 --> 2310
    line [2304, 2305, 2306, 2307, 2308, 2309, 2308, 2308]
```

2026-12-03 2,304 → 2027-01-02 2,308（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `be83878b7694` · [字段定义](../../DATASET.md)*

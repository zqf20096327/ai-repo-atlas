# ckksml/ckksml

⭐ 15 · Python · BSD-3-Clause · 推送 2026-12-17 · [GitHub](https://github.com/ckksml/ckksml) · [官网](https://ckksml.org) · 个人维护

**隐私场景下的加密推理库：CKKS 密文上运行 sklearn/XGBoost/PyTorch 模型**

一个对已训练模型做同态加密推理的 Python 库：客户端加密样本，服务端在密文上计算预测，只有客户端能解密结果，密码学来自 OpenFHE。每个模型保持 scikit-learn estimator 形式，通过 compile 步骤与 fhe 参数接入加密，加密参数、乘法深度与多项式近似由库自动选择；CKKS 将数千个值打包进单个密文，批量评估成本接近单样本。限制：训练在明文进行、不支持 bootstrapping、树模型单请求达数百 MB、密文不可跨客户端合并。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 161 个 scikit-learn 1.5 分类/回归/聚类/变换估计器及 pipeline，另有 XGBoost 与 PyTorch(skorch) 模块
- 客户端-服务端部署接口（FHEModelClient/Dev/Server），客户端包不含权重、阈值或叶节点值
- 密文与密钥使用长度前缀二进制格式，双方不反序列化对方发来的可执行对象
- 默认参数按 HE 标准目标 128-bit 安全性，支持差分隐私分位数输入边界

## 适用场景

- 服务方需在无法接触明文数据的前提下为客户打分
- 客户端不愿泄露特征样本的模型推理
- 批量加密评分任务（线性模型毫秒级、树/神经网络适合批处理）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Encrypted inference for scikit-learn, XGBoost and PyTorch models with the CKKS homomorphic encryption scheme.
> L16: ckksml evaluates trained models on encrypted data. The client encrypts its samples, the server computes the
> L20: Every ckksml model is a scikit-learn estimator with the class name and the parameters of the model it wraps.

## 星数曲线

```mermaid
xychart-beta
    title "ckksml/ckksml 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 16
    line [3, 14, 15, 15]
```

2026-12-17 3 → 2026-12-24 15（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `49872e275953` · [字段定义](../../DATASET.md)*

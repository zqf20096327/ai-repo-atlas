# enkando/ckksml

⭐ 15 · Python · BSD-3-Clause · 推送 2026-12-28 · [GitHub](https://github.com/enkando/ckksml) · [官网](https://ckksml.org) · 个人维护

**用 CKKS 同态加密对 sklearn/XGBoost/PyTorch 模型做加密推理**

一个 Python 库，将已训练的 scikit-learn、XGBoost 与 PyTorch 模型编译后在加密数据上求值：客户端加密样本，服务器在密文上计算预测，仅客户端可解密结果。每个模型封装为带原类名与参数的 sklearn 估计器，库自动选择加密参数、乘法深度与多项式近似。CKKS 将数千个值打包进一个密文，单次加密求值可批量处理样本；深度超出环容量的模型可在 Lattigo 后端用 bootstrapping 运行。三个 CKKS 后端（OpenFHE/Lattigo/SEAL）加自研实验性 Rust 引擎，pip 安装带预编译包，无需自行编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 封装 161 个 scikit-learn 估计器及 XGBoost/PyTorch（skorch 接口）模型
- 同一编译模型可在 OpenFHE、Lattigo、SEAL 三个 CKKS 后端上运行
- 深度超出环容量的模型在 Lattigo 上用 bootstrapping 运行
- 提供客户端-服务器部署格式，密文与密钥走长度前缀二进制协议

## 适用场景

- 数据不出客户端的前提下在服务器上求值模型预测
- 多方数据所有者共享密钥合并发送加密样本
- 在浏览器中运行加密推理的客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: Encrypted inference for scikit-learn, XGBoost and PyTorch models with the CKKS homomorphic encryption scheme.
> L17: ckksml evaluates trained models on encrypted data. The client encrypts its samples, the server computes the
> L24: Every ckksml model is a scikit-learn estimator with the class name and the parameters of the model it wraps.

## 星数曲线

```mermaid
xychart-beta
    title "enkando/ckksml 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-28 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9fe2e81f1b9c` · [字段定义](../../DATASET.md)*

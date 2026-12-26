# kanokobo/ckksml

⭐ 15 · Python · BSD-3-Clause · 推送 2026-12-26 · [GitHub](https://github.com/kanokobo/ckksml) · [官网](https://ckksml.org) · 个人维护

**对 scikit-learn/XGBoost/PyTorch 模型做 CKKS 加密推理的 Python 库**

ckksml 让已训练的机器学习模型在加密数据上做预测：客户端加密样本，服务器在密文上计算，只有客户端能解密结果。每个模型是带原模型类名与参数的 scikit-learn 估计器，增加 compile 步骤与 fhe 参数（disable/simulate/execute 三档）。密钥来自 OpenFHE、Lattigo 或 Microsoft SEAL 三个可选后端，CKKS 将数千个值打包进一个密文实现批量评估。线性模型毫秒级响应，树与神经网络适合批量评分；服务器假设为诚实但好奇方，不验证计算正确性。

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

- 支持 scikit-learn 1.7 全部分类/回归/聚类/异常检测/变换估计器共 161 类，以及 XGBoost 与 PyTorch（skorch 接口）
- 三个 CKKS 后端（OpenFHE/Lattigo/SEAL）运行同一编译程序，可用 CKKSML_BACKEND 指定
- Lattigo 后端支持 bootstrapping 与多方（多数据持有者）联合加密请求
- 提供 FHEModelClient/Dev/Server 部署组件与预编译 pip 包/Docker 镜像

## 适用场景

- 医疗机构在数据不出本地的前提下共享模型做加密批量评分
- 将训练好的 scikit-learn 管线以密文方式部署给外部客户端调用
- 多个数据持有方（医院/银行）共享密钥分片、合并为一次加密请求分摊成本

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: Encrypted inference for scikit-learn, XGBoost and PyTorch models with the CKKS homomorphic encryption scheme.
> L17: ckksml evaluates trained models on encrypted data. The client encrypts its samples, the server computes the
> L22: Every ckksml model is a scikit-learn estimator with the class name and the parameters of the model it wraps.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2dbcd46d19d3` · [字段定义](../../DATASET.md)*

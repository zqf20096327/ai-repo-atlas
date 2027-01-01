# saidrzouk/brain-tumor-federated

⭐ 12 · Python · 推送 2026-12-13 · [GitHub](https://github.com/saidrzouk/brain-tumor-federated) · 个人维护

**联邦学习脑肿瘤 MRI 四分类研究原型**

基于 PyTorch VGG16 与 Flower 的联邦学习研究原型：将脑部 MRI 分为胶质瘤、脑膜瘤、垂体瘤、无肿瘤四类，在集中式、IID 与非 IID（Dirichlet 分割）三种设定下训练并对比，多个模拟医院本地训练、仅上传权重、服务器以 FedAvg 聚合。部署采用 Docker Compose 启动服务器、三个客户端与 Gradio 网页应用；依赖 Kaggle 数据集，README 明确声明仅供研究教学、非医疗设备、不得用于诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- FedAvg 联邦训练，仅交换权重不共享图像，支持容错与客户端掉线后重新加入
- IID 与 Dirichlet 非 IID 数据分割，与集中式基线同测试集对比
- Docker Compose 一键启动服务器、3 个医院客户端与 Gradio 应用
- pytest 测试覆盖数据管线、模型、客户端/服务器与完整联邦轮次

## 适用场景

- 学习和实验联邦学习在医学影像分类中的流程
- 在自己的 MRI 图像上测试训练好的模型
- 研究 IID 与非 IID 数据分布对联邦训练效果的影响

## 场景标签

 · 领域:医学影像/联邦学习研究

## 证据(README 行号)

> L24: VGG16 model without ever exchanging their images, and a Gradio web app lets you
> L43: - **Transfer learning:** ImageNet-pretrained VGG16 with frozen convolutional
> L47: - **Interactive web app:** upload an MRI image, pick a model, and see the class

## 星数曲线

```mermaid
xychart-beta
    title "saidrzouk/brain-tumor-federated 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-14 10 → 2027-01-01 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `9425f613955f` · [字段定义](../../DATASET.md)*

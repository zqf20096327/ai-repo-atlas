# lilygeorgescu/AED

⭐ 34 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/lilygeorgescu/AED) · 组织维护

**视频异常事件检测论文的官方代码申请仓库**

TPAMI 2022 论文《A Background-Agnostic Framework with Adversarial Training for Abnormal Event Detection in Video》的官方仓库。源代码不直接开放，需填写表格并从学术邮箱发送申请，维护者每两周集中处理一次。仓库直接提供的内容包括：申请表、ShanghaiTech 与 Subway 数据集的 track/region 标注（CC BY-NC-ND 4.0）、RBDC/TBDC 非官方评测代码、检测结果的标注视频，以及用于外观自编码器训练的伪异常数据集构成说明。框架由目标检测器、外观与运动自编码器和分类器组成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代码需通过学术邮箱填写表格申请，每两周处理一批
- 提供 ShanghaiTech 与 Subway 数据集的 track/region 标注（CC BY-NC-ND 4.0）
- 提供 RBDC/TBDC 新评测指标的非官方评测代码
- 使用对抗学习策略构造伪异常样本用于训练

## 适用场景

- 复现该论文的视频异常事件检测方法
- 获取 ShanghaiTech/Subway 数据集的 track 标注用于 RBDC/TBDC 评测
- 参考其伪异常数据构造方式训练自编码器

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: This is the official repository of "A Background-Agnostic Framework with Adversarial Training for Abnormal Event Det
> L11: ### In order to receive our code fill in this form and send a copy to georgescu_lily@yahoo.com and raducu.ionescu@g
> L28:  - the form that must be filled in order to obtain our source code.

## 星数曲线

```mermaid
xychart-beta
    title "lilygeorgescu/AED 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-11"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-02 34 → 2026-12-11 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3869696657da` · [字段定义](../../DATASET.md)*

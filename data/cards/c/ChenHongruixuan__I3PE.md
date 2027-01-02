# ChenHongruixuan/I3PE

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ChenHongruixuan/I3PE) · 组织维护

**面向遥感影像的无监督单时相变化检测框架与 Python 包**

基于图内与图间 patch 交换的深度学习变化检测工具：仅用单张影像交换 patch 生成带标签的训练对，无需真实影像对和人工标注即可训练变化检测器；也支持用无标注真实影像对做自监督、少量标注影像对做半监督学习。提供预训练检测器（aerial/satellite，EfficientNet-B3/ResNet-50 编码器），一条命令即可对自有影像生成变化图，并内置 CVA、IR-MAD 等 6 种对比方法统一接口。要求 8 bit RGB 配准影像，分辨率约 0.5–3 m；Linux + Python 3.12 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单影像 patch 交换生成训练对，无需人工标注
- 预训练检测器首次使用时自动从 Hugging Face 下载
- 支持自监督与半监督的真实影像对微调
- 统一接口内置 6 种对比变化检测方法

## 适用场景

- 对前后两期航拍/卫星影像生成变化检测图
- 只有单时相影像时训练自己的变化检测器
- 复现 SYSU-CD 与 SECOND 基准评测
- 在 Python 脚本中加载检测器获取逐像素变化概率

## 场景标签

 · 领域:遥感/地球观测

## 证据(README 行号)

> L16: * **Learns from single images**: I3PE exchanges patches within an image and between images. This gives image pairs 
> L18: * **Ready to use**: trained detectors for aerial and satellite images, which you can apply to your own images with 
> L26:  change maps

## 星数曲线

```mermaid
xychart-beta
    title "ChenHongruixuan/I3PE 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-12-31 45 → 2027-01-02 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `58f3be13c044` · [字段定义](../../DATASET.md)*

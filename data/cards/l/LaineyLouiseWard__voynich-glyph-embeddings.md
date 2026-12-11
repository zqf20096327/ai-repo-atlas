# LaineyLouiseWard/voynich-glyph-embeddings

⭐ 3 · HTML · MIT · 推送 2026-11-04 · [GitHub](https://github.com/LaineyLouiseWard/voynich-glyph-embeddings) · 个人维护

**用预训练图像嵌入检验伏尼契手稿五种书吏假说的研究代码库**

对伏尼契手稿中 7,096 个手写字母 k 与 n 做机器学习古文书学分析：用 Faster R-CNN 与 SBB 二值化模型定位和清理字母，DINOv3 将每个字母转为 768 维嵌入，再以逻辑回归在留出的羊皮纸页上检验 Davis 的五书吏划分，并用高斯混合模型做无标签聚类。结论为 Scribe 1 与 2/3 可区分、2 与 3 不可靠区分。提供从页面扫描重建与直接重跑测试两条复现路径，代码 MIT 许可。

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

- DINOv3 预训练模型将每个字母编码为 768 维嵌入
- Faster R-CNN + SBB + U-Net 的字母检测与清理流程
- 按羊皮纸页分折的十折交叉验证与平衡准确率评估
- 无监督高斯混合聚类与交互式字母映射图

## 适用场景

- 复现或扩展手稿书吏区分的分类实验
- 将图像嵌入方法迁移到其他古文书/笔迹研究
- 在不依赖转录文本的情况下按字形比较手稿页面

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Abstract.** Palaeographers disagree on how many scribes wrote the Voynich manuscript. Lisa Fagin Davis identified 
> L16: This project measures the handwriting itself. Following Leif Denby's work on cloud images (Denby 2020), each letter
> L22: 3. Test whether a logistic regression can tell Davis's scribes apart on sheets held back from training.

## 星数曲线

```mermaid
xychart-beta
    title "LaineyLouiseWard/voynich-glyph-embeddings 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `12c42523ef18` · [字段定义](../../DATASET.md)*

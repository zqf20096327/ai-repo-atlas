# ccmusic-database/pianos

⭐ 35 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ccmusic-database/pianos) · [官网](https://www.modelscope.cn/models/ccmusic-database/pianos/resolve/master/mat.jpg) · 组织维护 · 中文 README

**钢琴录音音质分类模型：识别八个钢琴品牌/型号类别**

该项目将钢琴录音转换为 mel 频谱图，使用微调后的计算机视觉预训练深度学习骨干网络对音频进行分类，覆盖 Kawai、Steinway、Yamaha、Pearl River 等八个钢琴品牌/型号类别，README 中给出 SqueezeNet 分类正确率 92.37% 的对比实验结果。项目以数据集与模型形式发布，托管于 Hugging Face 与 ModelScope，用户可上传录制音频获取音质分类结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 钢琴录音转 mel 频谱图后用 CV 预训练骨干网络分类
- 覆盖 Kawai、Steinway、Yamaha 等八个品牌/型号类别
- SqueezeNet 分类正确率 92.37%（README 数据）
- 托管于 Hugging Face 与 ModelScope

## 适用场景

- 上传钢琴录音获取品牌/型号音质分类
- 作为音频分类研究的数据集与基线模型

## 场景标签

 · 领域:音频/音乐信息检索

## 证据(README 行号)

> L2: license
> L7: 钢琴音质判别器旨在使用先进的深度学习技术对不同品牌和型号的钢琴音质进行识别。具体而言，该模型涵盖了Kawai、Kawai Grand、YOUNG CHANG、HSINGHAI、Steinway Theatre、Steinway Gr

## 星数曲线

```mermaid
xychart-beta
    title "ccmusic-database/pianos 星数(近 2 点)"
    x-axis ["2026-10-18", "2026-12-28"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-10-18 35 → 2026-12-28 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `bd4571d104d3` · [字段定义](../../DATASET.md)*

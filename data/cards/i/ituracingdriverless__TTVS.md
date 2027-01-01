# ituracingdriverless/TTVS

⭐ 81 · Python · 推送 2026-12-31 · [GitHub](https://github.com/ituracingdriverless/TTVS) · 组织维护

**土耳其交通标志数据集：贡献标注换取全量访问**

由 ITU Racing Driverless 发起的土耳其交通标志众包数据集，收录 73 个团队标注的 6 万余张图像与 8 万余个 YOLO 格式边界框标签。访问机制为贡献换全量：需标注至少 500 张图像（可用 LabelImg/makesense.ai/CVAT），图像传 Google Drive、标签经 Git PR 提交，仓库提供类别号转换、标签校验与图像-标签合并脚本。旧版标签在 v1 tag 下。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 73 个团队、61,023 张图像、86,459 个 YOLO 格式标注
- 统一的 siniflar.yaml 共享类别编号体系
- 附带类别号转换、标签校验与数据合并脚本
- PR 中自动运行标签校验

## 适用场景

- 训练交通标志检测/分类模型
- 以标注贡献方式获取土耳其道路场景数据
- 为自动驾驶课程或比赛准备数据集

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: # TTVS (Türkiye Trafik Veri Seti)
> L37: LabelImg, makesense.ai ya da CVAT gibi bir programla görüntüdeki her levhayı ve trafik ışığını kutu içine alın, son

## 星数曲线

```mermaid
xychart-beta
    title "ituracingdriverless/TTVS 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 79 --> 82
    line [80, 81, 81]
```

2026-12-02 80 → 2027-01-01 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2cae5f064de5` · [字段定义](../../DATASET.md)*

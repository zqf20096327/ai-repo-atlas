# ituracingdriverless/TTVS

⭐ 81 · Python · 推送 2026-12-31 · [GitHub](https://github.com/ituracingdriverless/TTVS) · 组织维护

**土耳其交通标志数据集：贡献标注换取完整访问**

由 ITU Racing Driverless 发起的土耳其交通标志数据集协作项目：73 个团队通过标注至少 500 张图像换取完整数据集访问权，图像存于 Google Drive、YOLO 格式标注存于本仓库。README 提供完整的贡献流程：邮件申请、图像命名规范、LabelImg/makesense.ai/CVAT 标注、类编号转换为统一 siniflar.yaml 编号、校验脚本检查与 PR 提交。附带 Python 工具脚本完成标注校验、编号转换与图像标注合并，当前累计 61530 张图像、87525 个标注。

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

- 门槛式数据共享机制：标注 500 张图像换取完整数据集访问
- 统一的 siniflar.yaml 类编号体系，跨团队标注可合并
- 附带标注校验、编号转换、图像-标注合并三个 Python 工具脚本
- 标注采用 YOLO 格式，兼容 LabelImg、makesense.ai、CVAT

## 适用场景

- 训练土耳其交通标志检测/分类模型前获取标注数据
- 自动驾驶车队参与众包标注并贡献数据集
- 需要一个统一类编号的多团队交通标志标注基准

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L11: Bu veri setine erişebilmek için en az 500 adet görüntüyü etiketlemeniz gerekmektedir. Bu şekilde veri setimizin doğ
> L155: Erişiminiz açılınca Drive'daki `TTVS` klasörünü indirin, içindeki zip ve rar dosyalarını kendi takım klasörlerine 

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `81d16b1c2617` · [字段定义](../../DATASET.md)*

# adn-dan/taxonero

⭐ 31 · Python · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/adn-dan/taxonero) · 个人维护 · 中文 README

**自托管 AI 物种识别服务：识别照片中的动植物并写入 Immich 标签**

以独立 Docker 服务运行的物种识别工具，可接入 Immich 图库、本地文件夹或多个照片应用（darktable、Lightroom Classic、Apple Photos 等），检测照片中的主体框、识别物种（鸟类、哺乳动物、昆虫、植物、真菌等），并用 GBIF 数据核对物种是否分布在拍摄地。高置信度且邻近有记录的检测自动确认，家养动物默认跳过；确认后的层级标签写回 Immich，默认 DRY_RUN 且可一键撤销写入。提供仪表盘审阅、连拍合并、对比参考照片、性别/生活阶段识别（可选）与 CSV 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测主体框并识别物种，结合 GBIF 地理分布核对合理性
- 高置信度自动确认；蜘蛛、鱼类等易错类群强制人工审阅
- 只经 Immich 公共 API 工作，API key 限制 8 个权限，默认只读
- 界面支持 12 种语言，物种俗名覆盖 15 种语言

## 适用场景

- 为 Immich 照片库批量做自然物种标注与人工审阅
- 摄影整理工作流中识别野生动植物照片
- 为无 GPS 的扫描照片手动设点后重新排序候选物种
- 对外公开一个仅识别、不暴露照片的 /identify 页面

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: Self-hosted AI species identification for your photos (birds, mammals, reptiles, amphibians, insects, spiders,
> L25: - Detects the subjects in each picture (boxes), identifies the species, and checks it against geography
> L94:  image, 20 images per address every 10 minutes, 3 requests at once. Each image uses the AI models (GPU or CPU) of

## 星数曲线

```mermaid
xychart-beta
    title "adn-dan/taxonero 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-27"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-28 30 → 2026-12-27 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `48522dce872b` · [字段定义](../../DATASET.md)*

# adn-dan/taxonero

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/adn-dan/taxonero) · 个人维护 · 中文 README

**自托管照片物种识别服务：接入 Immich 自动鉴定并写回标签**

独立自托管服务，通过 Immich 公共 API 或本地文件夹/照片应用读取照片与视频，运行检测与物种识别模型，并用 GBIF 地理分布核对候选物种；高置信且附近有记录的结果自动确认，其余进入人工复核界面。默认 DRY_RUN，API key 限定 8 项权限且无删除权限，Immich 契约不一致时切换只读；确认结果以层级标签与描述块写回照片。界面支持 12 种语言，附带统计、CSV 导出与可选公开识别页。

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

- 检测主体并识别物种，结合 GBIF 地理分布校验
- 高置信自动确认，界界面按状态/类群批量复核
- 层级标签与描述写回 Immich，且可完整撤销
- 安全设计：只读契约、权限受限 API key、DRY_RUN 默认

## 适用场景

- 自动给我的 Immich 图库里的野生动物照片打物种标签
- 批量复核与确认照片识别结果并导出 CSV
- 给访客一个无需登录的单图识别页面

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: Self-hosted AI species identification for your photos (birds, mammals, reptiles, amphibians, insects, spiders,
> L25: - Detects the subjects in each picture (boxes), identifies the species, and checks it against geography
> L127: |No access to Immich's database, files or containers|Separate Docker service, API only|

## 星数曲线

```mermaid
xychart-beta
    title "adn-dan/taxonero 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-03 31 → 2027-01-01 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2b01e04e647c` · [字段定义](../../DATASET.md)*

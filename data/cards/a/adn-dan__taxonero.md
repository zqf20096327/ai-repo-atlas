# adn-dan/taxonero

⭐ 32 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/adn-dan/taxonero) · 个人维护

**自托管照片野生动植物物种识别服务**

在本地运行的物种识别工具：读取 Immich 图库、本地文件夹或照片应用（darktable、Lightroom Classic 等）中的照片，识别鸟类、哺乳动物、昆虫、植物等类群的主体，并校验物种与拍摄地是否相符；自行确认高置信结果，其余留给用户用键盘快速复核。按物种生成收藏页、分布地图、生命之树与统计。仅经用户请求才写回标签或 XMP 文件。Docker 部署或桌面版（Windows/macOS/Linux），首次分析需下载约 5 GB 模型，GPU 推荐但非必需。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 识别照片或视频中的多个主体并做地理分布校验
- 通过 Immich 公共 API 集成，使用的密钥无删除权限，写入可撤销
- 可选 BioCLIP 2.5 Huge 模型，配套 70,872 条物种名清单发布于 Hugging Face
- 12 种语言界面、15 种语言的物种名

## 适用场景

- 在自托管的 Immich 照片库中批量识别野生动植物
- 为自然观察照片按物种建立带分布地图的收藏集
- 把识别结果作为标签写回照片元数据

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L26: - **Identifies** each subject of a photo or video, and checks that the species lives where it was taken.
> L8: fungi and lichens. Everything runs on your own machine, on an Immich library, a folder, or a

## 星数曲线

```mermaid
xychart-beta
    title "adn-dan/taxonero 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-04 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e268280bdd4f` · [字段定义](../../DATASET.md)*

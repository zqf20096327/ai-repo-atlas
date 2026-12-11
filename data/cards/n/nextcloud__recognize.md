# nextcloud/recognize

⭐ 701 · PHP · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/nextcloud/recognize) · [官网](https://apps.nextcloud.com/apps/recognize) · 组织维护

**为 Nextcloud 媒体库自动识别人脸、物体、地标、音乐流派并打标签**

以 Nextcloud 应用形式安装的媒体自动打标工具：遍历媒体库，基于 EfficientNet v2 识别物体、Landmarks 数据集模型识别地标、face-api.js 提取比对面部特征、Musicnn 分类音乐流派、MoViNet 识别视频中的人类动作，并通过 Nextcloud 协作标签输出结果，可配合 memories 与 audioplayer 应用查看。图像处理在本机通过 Node.js 中的 Tensorflow.js 运行，不向云服务发送数据。要求 PHP 8.0+ 与 collaborative tags 应用；不支持处理端到端加密文件；维护处于有限投入状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人脸聚类、物体/地标识别、音乐流派分类、视频动作识别五类模型
- 处理全部在本机 Node.js + Tensorflow.js 完成，不发送数据到云服务
- 识别结果通过 Nextcloud 协作标签输出，可被 memories/audioplayer 等应用使用
- 提供 Ethical AI Rating 说明各模型训练数据与推理软件的开放性

## 适用场景

- 自动给 Nextcloud 相册按人脸和物体分类打标
- 给音乐库按流派自动归类并在 audioplayer 中浏览
- 识别视频中的人物动作并按标签检索

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: This app goes through your media collection and adds fitting tags, automatically categorizing your photos and music.
> L7: * 📷 👪 Recognizes faces and groups photos by faces that appear in them (GUI in the memories app)
> L62: This app does not send any sensitive data to cloud providers or similar services. All image processing is done on y

## 星数曲线

```mermaid
xychart-beta
    title "nextcloud/recognize 星数(近 5 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-21", "2026-12-06", "2026-12-11"]
    y-axis "stars" 699 --> 702
    line [700, 701, 700, 701, 701]
```

2026-11-12 700 → 2026-12-11 701（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `95f67d820e9b` · [字段定义](../../DATASET.md)*

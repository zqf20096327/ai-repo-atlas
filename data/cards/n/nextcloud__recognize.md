# nextcloud/recognize

⭐ 702 · PHP · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/nextcloud/recognize) · [官网](https://apps.nextcloud.com/apps/recognize) · 组织维护

**为 Nextcloud 媒体库自动打标签：识别人脸、物体、地标、音乐流派**

一个 Nextcloud 应用，遍历用户的媒体收藏并自动添加标签：识别人脸并按人脸分组照片、识别动物/风景/食物/物体、识别地标、按流派分类音乐、识别视频中的人类动作。标签通过 Nextcloud Collaborative Tags 写入，可与 memories、audioplayer、Contacts 等应用联动。推理使用捆绑的 Tensorflow.js（Node.js 运行），全部在本机处理，不向云端发送敏感数据。支持 x86/ARM 处理器，提供一键安装与源码安装方式。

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

- 识别人脸/物体/地标/音乐流派/视频动作并自动打标签
- 本地推理（Tensorflow.js on Node.js），不向云服务发送数据
- 识别到的人可自动关联 Contacts 应用联系人
- 通过 .noimage/.nomusic/.nomedia 文件排除指定目录

## 适用场景

- 自动为 Nextcloud 相册按人脸和物体分类
- 给音乐库按流派打标签后用 audioplayer 播放
- 在私有服务器上本地处理人脸识别，数据不出机器

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: This app goes through your media collection and adds fitting tags, automatically categorizing your photos and music.
> L62: This app does not send any sensitive data to cloud providers or similar services. All image processing is done on y

## 星数曲线

```mermaid
xychart-beta
    title "nextcloud/recognize 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-20", "2026-12-22", "2026-12-28", "2026-12-31"]
    y-axis "stars" 699 --> 704
    line [700, 701, 702, 703, 702, 702]
```

2026-12-02 700 → 2026-12-31 702（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e682fcc1bbd8` · [字段定义](../../DATASET.md)*

# Flex1-tech/AIC-Audio-Intelligence-Companion

⭐ 13 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Flex1-tech/AIC-Audio-Intelligence-Companion) · 个人维护

**本地离线音乐推荐助手：分析曲库并生成播放列表**

以 Python 3.12 与 Flet 构建的桌面音乐推荐应用，完全离线运行、不依赖云端服务。使用预训练 MusiCNN 模型（ONNX Runtime 本地推理）从音频文件提取 200 维声学嵌入，存入内嵌向量库 LanceDB，再以 MMR 算法在声学相似度与多样性之间平衡生成播放列表。支持 mp3/flac/ogg/wav/m4a 及含音轨的 mp4/webm 容器，BLAKE3 哈希去重，导出 M3U/M3U8，通过 VLC 或系统默认播放器外部播放。许可证为 PolyForm Noncommercial 1.0.0，商业使用需联系作者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MusiCNN 预训练模型经 ONNX Runtime 本地推理，提取 200 维声学嵌入
- LanceDB 向量库本地持久化，大集合自动建立 IvfPq 索引
- MMR 向量化推荐，平衡声学相关性与发现多样性
- 支持 Windows 安装包/便携版、Linux AppImage、macOS DMG 分发

## 适用场景

- 在不上传任何音频数据的前提下为本地曲库生成推荐播放列表
- 按声学相似度从大量文件中发现与收藏曲目接近的音乐
- 导出 M3U8 播放列表供任意播放器使用

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L19: AIC (Audio Intelligence Companion) est une application de recommandation musicale intelligente fonctionnant **100 %
> L21: Elle analyse votre bibliothèque multimédia à l'aide du réseau de neurones convolutionnel **MusiCNN**, extrait des r
> L108: |**Inférence IA**|ONNX Runtime|Exécution locale du modèle `msd-musicnn-1.onnx`|

## 星数曲线

```mermaid
xychart-beta
    title "Flex1-tech/AIC-Audio-Intelligence-Companion 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f0d11862bf46` · [字段定义](../../DATASET.md)*

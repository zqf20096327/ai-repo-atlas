# TalqinApp/talqin-api

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/TalqinApp/talqin-api) · [官网](https://www.talqin.app) · 组织维护

**古兰经诵读语音识别与逐词纠错的引擎与服务端**

Talqin 应用背后的引擎与服务端仓库：Python 引擎将录音切分（VAD）、用语音识别模型转写音素、在全文音素索引中定位经文位置，再逐词判定错误类型（漏词、字母错、标音错、不确定）。设备端用 26 MB 小模型本地跟随诵读，服务器端用大模型做错误判定（GPU 可加速约三倍）。提供 Docker 部署公共服务器、git clone 源码运行判定服务器的步骤，并附 Dart/TypeScript 双端 tracker。当前诵读传承为 Warsh。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 音频 VAD 切分 + 音素级 ASR + 全经文定位 + 逐词纠错的四步流水线
- 设备端 26 MB 小模型本地运行，语音不出设备
- 判定服务器支持 --int8 无 GPU 模式与网络开放配置
- 错误判定类别：correct/wrong tashkeel/wrong letter/missing/unsure

## 适用场景

- 跟随诵读者逐词定位其在古兰经中的进度
- 检测诵读录音中的漏词、字母与标音错误
- 为应用自建诵读判定服务器

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L4:  The engine that listens to a Quran recitation, finds its place, and checks every word.
> L20: Talqin is a free and open source app that follows a Quran recitation word by word and finds its mistakes, with AI. 
> L96: 2. **Hearing** (`asr.py`): the model writes the sounds of each piece, with how sure it is of each.

## 星数曲线

```mermaid
xychart-beta
    title "TalqinApp/talqin-api 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15e0994d7629` · [字段定义](../../DATASET.md)*

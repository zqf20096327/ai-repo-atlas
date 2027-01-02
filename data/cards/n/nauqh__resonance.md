# nauqh/resonance

⭐ 11 · TypeScript · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/nauqh/resonance) · [官网](https://musicotherapy.vercel.app/) · 个人维护

**音乐品味诊断应用：选歌或调音频特征得诊断与推荐**

一个 FastAPI + Next.js 的音乐推荐 Web 应用：用户最多选五首歌、设定心情或调整七个音频特征，系统输出诊断结果、交互式图表和最多九首推荐及可下载的收据，无需账号或流媒体登录。核心引擎读取本地 2,190 首 2000–2023 年热门歌曲数据，将音频特征转为百分位并按距离与流派相似度排序，不调用在线 Spotify API。可选的书面问诊功能使用访客自带的 OpenAI key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地数据集（2,190 首热门歌曲）驱动，无需实时 Spotify API
- 基于音频特征百分位、距离与流派相似度的排序推荐
- 前端 11 个样例用例可在无后端情况下运行
- 可选书面问诊使用访客自带 OpenAI key，应用不保存该 key

## 适用场景

- 我想根据几首喜欢的歌获得同风格推荐
- 想以娱乐方式给自己的音乐品味做一次诊断
- 本地部署一个不依赖外部音乐 API 的推荐 demo

## 场景标签

`推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L3: A satirical music taste clinic. Choose up to five songs, start with a mood, or adjust seven audio traits. Get a diag
> L30: - The engine converts audio features to percentiles, averages the selected songs, then applies manual overrides. It
> L36: - Standard checkup settings, including song IDs, appear in the results URL. Optional written consultations use `POS

## 星数曲线

```mermaid
xychart-beta
    title "nauqh/resonance 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-31 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `8f69460877a6` · [字段定义](../../DATASET.md)*

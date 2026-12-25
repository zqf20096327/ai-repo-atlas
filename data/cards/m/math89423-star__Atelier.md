# math89423-star/Atelier

⭐ 4 · Vue · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/math89423-star/Atelier) · [官网](https://math89423-star.github.io/Atelier/showcase/) · 个人维护 · 中文 README

**给短剧/漫画/插画创作者的 AI 分镜与提示词方案工作台**

Flask+Vue 的方案工作台：把故事草稿经剧本、结构门、自动拆镜，整理成含画面、英文提示词、台词与备注的交付包（ZIP+manifest.json）。LLM 只出草稿，suggest 不落库、confirm 才写盘，human-in-loop 写在接口里。本仓不直连生图/生视频、不存生成 key、不建任务队列，生产调度归执行侧 L-Port；数据以 backend/data/*.json 为真源，原子写、集可冻结版本、回退需显式 reopen。Docker Compose 三容器部署，首次启动须先设管理员密码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句故事自动拆镜，输出带 manifest.json（sha256+文件清单）的交付包
- 角色工坊 18 槽位（3 身位×2 着装状态×3 朝向）与锁面设定
- 提示词按引擎分组装：8-block 静帧、H3 I2VA、PixAI 视频句式
- 61 份 SKILL.md 项目资产，含 IF/THEN 规则与自检清单

## 适用场景

- 把一句故事拆成四镜的可交付分镜方案
- 管理二次元角色设定与多引擎提示词
- 多用户项目隔离的剧本/分镜协作工作台

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L41: 故事草稿、角色设定、单集剧本、分镜、8-block 提示词——在本仓敲定方向、镜数、时长、运镜、内容级别、着装状态与 `gen_mode`，打包成带 `manifest.json` 的方案；生产调度（排队、重试、key、媒体库）与
> L56: `故事发散 → 人工确认 → 剧本 → 结构门 → 自动拆镜 → 导演包 / 单图方案 → 本地导出（历史回执只读）`。LLM 只出草稿：`suggest` 永不写库，`confirm` 才落盘——human-in-loop 写在
> L44: > 本仓不直连生图 / 生视频、不存生成 key、不建任务队列、不建成品库。

## 星数曲线

```mermaid
xychart-beta
    title "math89423-star/Atelier 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1961845c63f5` · [字段定义](../../DATASET.md)*

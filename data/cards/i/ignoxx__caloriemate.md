# ignoxx/caloriemate

⭐ 44 · TypeScript · 推送 2026-06-10 · [GitHub](https://github.com/ignoxx/caloriemate) · 个人维护

**自托管卡路里追踪应用：拍照识别食物估算热量与蛋白质**

个人开源项目，通过给餐食拍照由 AI 视觉模型给出热量与蛋白质粗略估算，用户可补充文字描述后重新分析以提升估计。使用 CLIP 嵌入检测与以往记录相似的食物，加快对常吃食物的识别。基于 Go + PocketBase（提供认证、数据库、文件存储）与 React/TypeScript 前端，数据存于 Docker 卷可备份恢复。作者声明估算为粗略近似，非医疗级精确追踪工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照后由 AI 视觉模型估算卡路里与蛋白质，可补充描述后重新分析
- CLIP 嵌入检测相似餐食，随使用加快识别常吃食物
- Docker Compose 一键自托管，数据存于卷中支持备份恢复
- 支持 OpenRouter 云端或 Ollama 本地两种 AI 后端

## 适用场景

- 自拍餐食照片追踪每日热量与蛋白质摄入
- 不称重不精确测量、只想建立饮食习惯意识
- 在本地自托管环境中记录并保存自己的饮食数据

## 场景标签

 · 领域:健康/营养追踪

## 证据(README 行号)

> L6: A personal project I built to help track what I eat without overthinking it. The idea is simple: snap a photo of you
> L16: - AI analyzes it and gives you rough calorie/protein estimates
> L180: - **AI**: OpenRouter (recommended, uses Gemini 2.5 Flash) or Ollama (self-hosted) for meal analysis, OpenAI CLIP f

## 星数曲线

```mermaid
xychart-beta
    title "ignoxx/caloriemate 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-12-04 44 → 2026-12-10 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `81d6e9e506f3` · [字段定义](../../DATASET.md)*

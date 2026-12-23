# muhammadrafifatihulihsan/seporsee

⭐ 4 · Dart · 推送 2026-12-13 · [GitHub](https://github.com/muhammadrafifatihulihsan/seporsee) · 个人维护

**面向印尼用户的 Android 食物扫描、营养记录与 AI 营养咨询应用**

seporsee 是一款印尼语（id-ID）Android/Web 应用，通过相机识别食物与包装营养标签：端上用 Google ML Kit 做照片可用性检查与文字识别，再将照片发送至 DeepSeek API 提出食物成分候选或读取标签数值；营养计算基于 TKPI 2020、USDA FoodData Central 等结构化数据库确定性计算，并支持饮食日志、七日趋势、过敏原标记与基于检索的 AI 营养助手对话。架构为 Flutter 客户端 + TypeScript Fastify 后端 + PostgreSQL/对象存储，提供 APK 下载与本地开发流程（需 Node.js、pnpm、Flutter SDK 等工具链）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 相机扫描食物与包装营养标签，ML Kit 端上预检 + DeepSeek 识别成分
- 基于 TKPI 2020 与 USDA FoodData Central 的确定性营养计算
- AI 营养助手支持问答、双图对比与过敏原/偏好个性化
- 饮食日志、七日趋势与加密缓存，照片服务器端 10 天过期

## 适用场景

- 拍下饭菜或包装标签，估算每份的热量与营养素
- 记录每日饮食并查看一周摄入趋势
- 向 AI 助手咨询营养知识、比较两种食物或按过敏原选餐

## 场景标签

`RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L50: **seporsee** adalah aplikasi Android berbahasa Indonesia (`id-ID`, `Asia/Jakarta`) untuk mengenali makanan melalui 
> L93: Kamera dan Galeri memakai alur pindai yang sama. Google ML Kit memeriksa objek dan kata kunci label di perangkat. S
> L134: |Model AI|DeepSeek API (`deepseek-flash` di backend)|Identifikasi kandidat makanan dari foto layak serta penyusuna

## 星数曲线

```mermaid
xychart-beta
    title "muhammadrafifatihulihsan/seporsee 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `3321f2e3cb4c` · [字段定义](../../DATASET.md)*

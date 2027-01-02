# rasidi3112/AgriVision-NTB

⭐ 14 · Dart · MIT · 推送 2026-12-29 · [GitHub](https://github.com/rasidi3112/AgriVision-NTB) · 个人维护

**面向印尼西努沙登加拉农民的植物病害识别与农场记录应用**

Flutter + FastAPI 构建的移动应用，为西努沙登加拉（NTB）农民提供叶片拍照病害识别（含严重程度估计）、AI 咨询（离线时由百科回答）、BMKG 天气与喷药时机建议、病害分布地图、农事记录与肥料计算，内置 82 种病害、10 种作物、20 种农药的百科，支持 5 种当地语言。用户自填 Groq API key 后照片诊断直接经 Groq 完成、无服务器参与；可选共享服务器用于免填 key 与社区疫情地图。README 注明诊断准确性尚未在 NTB 田间验证，免费 Groq 额度有每日请求限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 叶片拍照病害识别与严重程度估计
- 用户提供 Groq API key 后无需服务器即可诊断
- BMKG 天气覆盖 117 个区、病害风险与最佳喷药日
- 82 种病害 / 10 种作物 / 20 种农药百科，5 种语言

## 适用场景

- 农民拍照识别作物病害并获取初步严重程度
- 按当地天气查看病害风险与最佳喷药日期
- 记录地块、成本并计算肥料与喷药用量

## 场景标签

`目标检测` `聊天机器人` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L27: - **Scan daun:** dugaan penyakit, dan keparahan yang diukur dari foto
> L45: console.groq.com/keys. Diagnosis foto dan konsultasi langsung aktif,

## 星数曲线

```mermaid
xychart-beta
    title "rasidi3112/AgriVision-NTB 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-26 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `51a990f5d3d9` · [字段定义](../../DATASET.md)*

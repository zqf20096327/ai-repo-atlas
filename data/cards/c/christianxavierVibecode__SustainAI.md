# christianxavierVibecode/SustainAI

⭐ 18 · HTML · 推送 2026-11-15 · [GitHub](https://github.com/christianxavierVibecode/SustainAI) · [官网](https://sustainai-nine.vercel.app) · 个人维护

**面向公众的垃圾识别与植物病害分析 Web 应用**

基于 SvelteKit 的 Web 应用，通过 Gemini 多模态 API 分析垃圾与植物图片。两大模块：Waste Analyzer 识别并分类垃圾、说明环境影响、给出回收建议及垃圾银行价格与位置信息（演示版使用示例数据集）；Plant Disease Analyzer 识别植物及病虫害迹象，给出症状、原因、护理与预防建议。后端按模块使用硬编码 prompt 要求 Gemini 返回 JSON 并校验结构，结果存入 PostgreSQL，提供含统计与图表的 Dashboard、历史记录与账号管理。README 明确提示分析结果仅具指示性、不能替代专家诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模块图像分析：垃圾分类与植物病虫害识别
- Gemini API + 硬编码 prompt，后端校验 JSON 响应结构
- Dashboard 提供分析统计、价格波动折线图与分类饼图
- PostgreSQL 数据库设计含 7 张表及关系图

## 适用场景

- 对家庭垃圾拍照识别并获取回收处理建议
- 查询垃圾银行价格与投放位置参考
- 初步判断植物病虫害迹象并获取护理建议

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L22: **SustainAI** adalah aplikasi web yang memanfaatkan AI multimodal untuk menganalisis gambar sampah dan tanaman yang
> L60: Backend menggunakan instruksi khusus (_hardcoded prompt_) sesuai modul untuk mengarahkan Gemini API menghasilkan re
> L166: |Gemini API|Mesin AI multimodal untuk analisis gambar.|

## 星数曲线

```mermaid
xychart-beta
    title "christianxavierVibecode/SustainAI 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-25 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f32be05b0551` · [字段定义](../../DATASET.md)*

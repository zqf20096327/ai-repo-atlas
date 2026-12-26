# christianxavierVibecode/SustainAi_Analyzer_App

⭐ 18 · TypeScript · 推送 2026-11-25 · [GitHub](https://github.com/christianxavierVibecode/SustainAi_Analyzer_App) · [官网](https://analazer-app.vercel.app) · 个人维护

**上传图片/PDF 即分析简历、植物病害与垃圾分类的 AI Web 应用**

基于 Next.js + TypeScript + Tailwind 的 Web 应用，用户上传图片或 PDF 后由 Gemini API 在服务端完成三类分析：简历评分、植物病害检测、垃圾分类。服务端采用硬编码 prompt 注入并将响应解析为固定 JSON 结构，API Key 经后端代理保管。支持印尼语与英语界面，可部署于 Vercel，本地运行需 Node.js 与三个 Gemini API Key。MIT 开源，欢迎贡献。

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

- 三类图像分析：简历检查、植物病害检测、垃圾分类
- 服务端 hardcoded prompt 注入，输出固定结构 JSON（score/score_reason 等）
- API Key 经后端代理，前端不直接处理图像与密钥
- 印尼语/英语双语界面

## 适用场景

- 上传简历 PDF 获取评分与改进建议
- 拍摄作物叶片照片检测病虫害
- 拍照识别垃圾类别辅助分类

## 场景标签

`目标检测` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L24: - 🤖 Analisis gambar atau pdf berbasis AI yang mendalam.
> L45:  📄 Analisis CV, 🌱 Hama Tanaman dan 🗑️ Klasifikasi Sampah
> L79: 1. gemini-3-flash: Menggunakan API Key dari Google AI Studio untuk memproses multimodal (teks dan gambar).

## 星数曲线

```mermaid
xychart-beta
    title "christianxavierVibecode/SustainAi_Analyzer_App 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-25 18 → 2026-12-26 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `67a3b9d50291` · [字段定义](../../DATASET.md)*

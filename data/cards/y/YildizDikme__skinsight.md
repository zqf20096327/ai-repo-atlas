# YildizDikme/skinsight

⭐ 5 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/YildizDikme/skinsight) · [官网](https://analyze-your-skin.vercel.app) · 个人维护

**无需训练模型、调用 YouCam API 的 AI 皮肤分析网站模板**

一个完整的 Next.js 应用：用户配置 YouCam API key 后上传自拍，可获得纹理、毛孔、泛红、黑眼圈、皱纹、水分、光泽、油性等皮肤评分、皮肤年龄、热力图与遮罩叠加图，并在界面旁展示原始 JSON 请求与响应。所有分数与可视化均直接来自 API 返回，应用内不做二次计算。需 Node.js 20+ 与 YouCam API 账户，支持 Vercel 部署；README 强调结果仅供美容信息参考、非医学诊断，公开部署前需处理配额消耗与面部数据合规（GDPR/KVKK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上传自拍返回皮肤评分、皮肤年龄、热力图与遮罩叠加
- 界面旁展示原始 JSON 请求与响应，便于二次开发
- 内置知情同意步骤与隐私声明页面模板
- .mcp.json 连接 YouCam MCP 服务器辅助开发

## 适用场景

- 快速搭建一个不需要自己训练模型的皮肤分析网站
- 在 API 原始 JSON 响应基础上开发自己的美容类产品
- 演示面部图像分析 API 的完整接入流程（上传/轮询/展示）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Build your own AI skin analysis website without training a model.
> L5: This is a complete Next.js app. You add a YouCam API key, upload a selfie, and get skin scores, skin age, heatmaps, 
> L35: Every score and visual on screen comes directly from the API response. Nothing is calculated or invented in the app

## 星数曲线

```mermaid
xychart-beta
    title "YildizDikme/skinsight 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-17"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-17 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `aa5008e66b9f` · [字段定义](../../DATASET.md)*
